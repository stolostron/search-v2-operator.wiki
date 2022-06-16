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
---
apiVersion: apps.open-cluster-management.io/v1
kind: PlacementRule
metadata:
  name: search-collector-config-placement
  namespace: open-cluster-management-agent-addon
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
---
apiVersion: policy.open-cluster-management.io/v1
kind: PlacementBinding
metadata:
  name: search-collector-config-placement
  namespace: open-cluster-management-agent-addon
placementRef:
  name: search-collector-config-placement
  apiGroup: apps.open-cluster-management.io
  kind: PlacementRule
subjects:
  - name: search-collector-config
    apiGroup: policy.open-cluster-management.io
    kind: Policy
```