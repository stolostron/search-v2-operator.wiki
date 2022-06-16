Starting in ACM 2.5, you can control which resources are collected by search using allow/deny rules.

## Feature spec
https://github.com/stolostron/search-collector#dev-preview-search-configurable-collection

## Distribute the ConfigMap to the managed clusters using a policy

We can create a policy to distribute the ConfigMap `search-collector-config` to the managed clusters.
In this example, we create a Policy with the configuration to stop collecting the Kubernetes resource `secrets` from all managed clusters where the search add-on is available.


#### Sample Policy
Update the AllowResources and DenyResources in the ConfigMap definition.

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

Update the clusterSelector to match the clusters where you want to change the search config.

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
A current limitation is that the search add-on must be restarted to recognize a new search-collector-config. We can use a temporary policy to stop (scale down to 0) the search add-on in the managed clusters.

**IMPORTANT: This policy only stops the search add-on so you must remove or disable the policy to allow the search add-on to start again.**

#### Sample Policy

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
Use the same placement rule created above.

#### Sample PlacementBinding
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