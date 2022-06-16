Use an ACM policy to distribute the search-collector-config to the managed clusters.

**LIMITATION: Currently this requires that the search-collector pod is restarted manually.**

In this example we want search to stop collecting the Kubernetes resource `secrets`.


### Sample Policy, PlacementRule, and PlacementBinding

```
apiVersion: policy.open-cluster-management.io/v1
kind: Policy
metadata:
  name: search-collector-config
  namespace: open-cluster-management-agent-addon
  annotations:
    policy.open-cluster-management.io/categories: CM Configuration Management
    policy.open-cluster-management.io/controls: CM-2 Baseline Configuration
    policy.open-cluster-management.io/standards: NIST SP 800-53
  creationTimestamp: 2022-06-15T03:30:33Z
  generation: 6
  managedFields:
    - apiVersion: policy.open-cluster-management.io/v1
      fieldsType: FieldsV1
      fieldsV1:
        f:metadata:
          f:annotations:
            .: {}
            f:policy.open-cluster-management.io/categories: {}
            f:policy.open-cluster-management.io/controls: {}
            f:policy.open-cluster-management.io/standards: {}
        f:spec:
          .: {}
          f:disabled: {}
          f:policy-templates: {}
          f:remediationAction: {}
      manager: unknown
      operation: Update
      time: 2022-06-15T03:30:33Z
    - apiVersion: policy.open-cluster-management.io/v1
      fieldsType: FieldsV1
      fieldsV1:
        f:status:
          .: {}
          f:compliant: {}
          f:placement: {}
          f:status: {}
      manager: governance-policy-propagator
      operation: Update
      subresource: status
      time: 2022-06-15T15:23:13Z
  resourceVersion: "1857614"
  uid: 5ae35d20-5bc1-4efd-b651-e8fbc49abdac
spec:
  disabled: false
  policy-templates:
    - objectDefinition:
        apiVersion: policy.open-cluster-management.io/v1
        kind: ConfigurationPolicy
        metadata:
          name: search-collector-config
        spec:
          namespaceSelector:
            exclude:
              - kube-*
              - openshift-*
            include:
              - open-cluster-management-agent-addon
          object-templates:
            - complianceType: musthave
              objectDefinition:
                apiVersion: v1
                data:
                  DeniedResources: |-
                    - apiGroups:
                        - ""
                      resources:
                        - secrets
                kind: ConfigMap
                metadata:
                  name: search-collector-config
          remediationAction: inform
          severity: low
  remediationAction: enforce
status:
  compliant: Compliant
  placement:
    - placementBinding: search-collector-config-placement
      placementRule: search-collector-config-placement
  status:
    - clustername: jorge-amex-m1
      clusternamespace: jorge-amex-m1
      compliant: Compliant
    - clustername: local-cluster
      clusternamespace: local-cluster
      compliant: Compliant
---
apiVersion: apps.open-cluster-management.io/v1
kind: PlacementRule
metadata:
  name: search-collector-config-placement
  namespace: open-cluster-management-agent-addon
  annotations:
    open-cluster-management.io/user-group: c3lzdGVtOmNsdXN0ZXItYWRtaW5zLHN5c3RlbTphdXRoZW50aWNhdGVk
    open-cluster-management.io/user-identity: a3ViZTphZG1pbg==
  creationTimestamp: 2022-06-15T03:30:33Z
  generation: 1
  resourceVersion: "1047403"
  uid: f7a345ef-c502-4279-9325-f832d409ddd2
spec:
  clusterConditions:
    - status: "True"
      type: ManagedClusterConditionAvailable
  clusterSelector:
    matchExpressions:
      - key: cloud
        operator: In
        values:
          - Amazon
status:
  decisions:
    - clusterName: jorge-amex-m1
      clusterNamespace: jorge-amex-m1
    - clusterName: local-cluster
      clusterNamespace: local-cluster
---
apiVersion: policy.open-cluster-management.io/v1
kind: PlacementBinding
metadata:
  name: search-collector-config-placement
  namespace: open-cluster-management-agent-addon
  creationTimestamp: 2022-06-15T03:30:33Z
  generation: 1
  resourceVersion: "589559"
  uid: 1399d602-4ba1-4201-9340-351b34edc9c4
placementRef:
  name: search-collector-config-placement
  apiGroup: apps.open-cluster-management.io
  kind: PlacementRule
subjects:
  - name: search-collector-config
    apiGroup: policy.open-cluster-management.io
    kind: Policy
```