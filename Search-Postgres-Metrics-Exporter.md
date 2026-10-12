# Search Postgres Metrics Exporter

Adds a [postgres_exporter](https://github.com/prometheus-community/postgres_exporter) sidecar to the `search-postgres` deployment so Prometheus can scrape PostgreSQL metrics (connections, replication lag, table stats, etc.).

Because the search-v2-operator reconciles the `search-postgres` deployment, the operator must be paused first or it will revert the sidecar patch.

## Prerequisites

- `oc` CLI authenticated as cluster-admin
- The Search CR is deployed and `search-postgres` is running in `open-cluster-management`

## Setup

### 1. Pause Search CR reconciliation

Annotate the Search CR so the operator stops reconciling. This prevents it from reverting the sidecar patch.

```bash
oc annotate search search-v2-operator -n open-cluster-management search-pause="true"
```

Verify the operator has stopped reconciling:

```bash
oc get search search-v2-operator -n open-cluster-management -o jsonpath='{.metadata.annotations.search-pause}'
# Expected: true
```

### 2. Create the metrics Service

Exposes port 9187 on the postgres exporter sidecar.

```bash
oc apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: search-postgres-metrics
  namespace: open-cluster-management
  labels:
    app: search
    name: search-postgres-metrics
spec:
  selector:
    name: search-postgres
  ports:
  - name: metrics
    port: 9187
    targetPort: metrics
    protocol: TCP
EOF
```

### 3. Create the ServiceMonitor

Tells Prometheus to scrape the metrics endpoint every 30 seconds.

```bash
oc apply -f - <<'EOF'
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: search-postgres-exporter
  namespace: open-cluster-management
  labels:
    app: search
spec:
  namespaceSelector:
    matchNames:
    - open-cluster-management
  selector:
    matchLabels:
      name: search-postgres-metrics
  endpoints:
  - port: metrics
    interval: 30s
EOF
```

### 4. Patch the deployment with the exporter sidecar

Adds the `prometheus-postgres-exporter` container to the `search-postgres` pod. It connects to Postgres over localhost using credentials from the `search-postgres` secret.

```bash
oc patch deployment search-postgres -n open-cluster-management --type=strategic --patch '
spec:
  template:
    spec:
      containers:
      - name: prometheus-postgres-exporter
        image: registry.redhat.io/multicluster-globalhub/multicluster-globalhub-postgres-exporter-rhel9:63c35310c8b87f1a1231c505f70cab89f5ad5031
        imagePullPolicy: IfNotPresent
        args:
        - "--web.listen-address=:9187"
        env:
        - name: DATA_SOURCE_URI
          value: "localhost:5432/search?sslmode=disable"
        - name: DATA_SOURCE_USER
          valueFrom:
            secretKeyRef:
              name: search-postgres
              key: database-user
        - name: DATA_SOURCE_PASS
          valueFrom:
            secretKeyRef:
              name: search-postgres
              key: database-password
        ports:
        - name: metrics
          containerPort: 9187
          protocol: TCP
        livenessProbe:
          httpGet:
            path: /
            port: metrics
          timeoutSeconds: 3
        readinessProbe:
          httpGet:
            path: /
            port: metrics
          timeoutSeconds: 1
        resources:
          requests:
            cpu: 10m
            memory: 32Mi
          limits:
            memory: 64Mi
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          privileged: false
          readOnlyRootFilesystem: true
          runAsNonRoot: true'
```

### 5. Create the NetworkPolicy

Allows the `openshift-monitoring` namespace (Prometheus) to reach port 9187 on the postgres pod.

```bash
oc apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring-to-postgres-exporter
  namespace: open-cluster-management
  labels:
    app: search
spec:
  podSelector:
    matchLabels:
      app: search
      component: search-v2-operator
      name: search-postgres
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: openshift-monitoring
    ports:
    - protocol: TCP
      port: 9187
EOF
```

### 6. Verify

Confirm the sidecar is running and metrics are being served:

```bash
# Check the pod has 2 containers
oc get pods -n open-cluster-management -l name=search-postgres -o jsonpath='{.items[0].spec.containers[*].name}'
# Expected: search-postgres prometheus-postgres-exporter

# Port-forward and curl metrics
oc port-forward -n open-cluster-management svc/search-postgres-metrics 9187:9187 &
curl -s http://localhost:9187/metrics | head -20
kill %1
```

## Teardown

To remove the exporter and resume operator reconciliation:

```bash
# Remove the sidecar resources
oc delete servicemonitor search-postgres-exporter -n open-cluster-management
oc delete service search-postgres-metrics -n open-cluster-management
oc delete networkpolicy allow-monitoring-to-postgres-exporter -n open-cluster-management

# Resume operator reconciliation (this will also revert the sidecar patch)
oc annotate search search-v2-operator -n open-cluster-management search-pause-
```
