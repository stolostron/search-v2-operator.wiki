Starting in ACM 2.5, you can control which resources are collected by search using allow/deny rules.

## Feature spec
https://github.com/stolostron/search-collector#dev-preview-search-configurable-collection

## Distribute the ConfigMap to the managed clusters using a policy

We can create a policy to distribute the ConfigMap `search-collector-config` to the managed clusters.
In this example, we create a Policy with the configuration to stop collecting the Kubernetes resource `secrets` from all managed clusters where the search add-on is available.


#### Sample Policy
**Required:** Update the `AllowResources` and `DenyResources` in the ConfigMap definition. Look for comment in the sample.

```yaml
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
                data:                     ## <-- Update this section
                  AllowedResources: |-
                    - apiGroups:
                        - "*"
                      resources:
                        - "*"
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
```

#### Sample PlacementRule

**Optional:** Update the clusterSelector if you want to change which managed clusters will get updated. Look for comment in the sample.

```yaml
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
    matchExpressions:                             ## <-- Update this section
      - key: feature.open-cluster-management.io/addon-search-collector
        operator: In
        values:
          - available
```

#### Sample PlacementBinding
No changes are needed for this sample.
```yaml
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

## Restart the search collector add-on using a policy
A current limitation is that the search add-on pod must restart to recognize a new `search-collector-config`. We can use a temporary policy to stop (scale down to 0) the search add-on in the managed clusters.

**IMPORTANT: This policy only stops the search add-on so you must remove or disable the policy to allow the search add-on to start again.**

#### Sample Policy
No changes are needed for this sample.
```yaml
apiVersion: policy.open-cluster-management.io/v1
kind: Policy
metadata:
  name: temp-stop-search-addon
  namespace: open-cluster-management-agent-addon
spec:
  disabled: false
  policy-templates:
    - objectDefinition:
        apiVersion: policy.open-cluster-management.io/v1
        kind: ConfigurationPolicy
        metadata:
          name: policy-pod
        spec:
          namespaceSelector:
            exclude: []
            include:
              - open-cluster-management-agent-addon
          object-templates:
            - complianceType: musthave
              objectDefinition:
                apiVersion: apps/v1
                kind: Deployment
                metadata:
                  name: klusterlet-addon-search
                spec:
                  replicas: 0
          remediationAction: enforce
          severity: low
  remediationAction: enforce
```

#### Sample PlacementRule
Use the same PlacementRule created before.

#### Sample PlacementBinding
No changes are needed for this sample. You could also edit the PlacementBinding created before.
```yaml
apiVersion: policy.open-cluster-management.io/v1
kind: PlacementBinding
metadata:
  name: temp-stop-search-addon-placement
  namespace: open-cluster-management-agent-addon
placementRef:
  name: search-collector-config-placement
  apiGroup: apps.open-cluster-management.io
  kind: PlacementRule
subjects:
  - name: temp-stop-search-addon
    apiGroup: policy.open-cluster-management.io
    kind: Policy
```