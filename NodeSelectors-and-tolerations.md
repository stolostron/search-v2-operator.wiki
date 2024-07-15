# Taint and Toleration Scenarios for Search Pods
## Overview

Taints and tolerations in Kubernetes are mechanisms to ensure that pods are scheduled only on appropriate nodes. A taint on a node allows the node to repel a set of pods. Tolerations are applied to pods to allow them to schedule onto nodes with matching taints. This document covers how search pods respond under three different taint/toleration configurations: for the hub only, for managed clusters only, and for both.

Hub cluster pods will have infra tolerations by default, so that pods will get scheduled on infra tainted nodes, if available. These infra tolerations are propagated by the multiclusterhub-operator pod to the Search CR (search-v2-operator) and passed on to Search pods on the hub. https://github.com/stolostron/multiclusterhub-operator/blob/b3fef20c912509eb7fdc3593e95fac1859ae8603/pkg/utils/utils.go#L481

### Scenario 1: Search Pods with Taint/Toleration for Hub Only

#### Configuration 1: Default

    Hub Cluster: Nodes in the hub cluster have no infra labels and taints.
    Search Pods: Have infra tolerations on the pods. No node selectors on the hub pods.

Expected Behavior:

    Search Pods on Hub: The search pods will have infra tolerations passed down by the mch-operator. The pods can run on any node. If there are any nodes with infra label and taints, then the pods can be scheduled on these nodes.
    Outcome: Search functionality should work seamlessly on the hub and the pods should get scheduled on any node. No changes on managed cluster pods.

#### Configuration 2: Customize MCH with a custom Node Selector
    Hub Cluster: Infra node selector added on MCH. 

Expected Behavior:
    Search Pods on Hub: This infra node selector should get propagated to Search CR and then to the Search pods. Search pods would restart with the added node selector. If there is no matching nodes available, pods will remain pending. If there is a matching node with infra label and taints, the pods will get scheduled there.
    Outcome: Search functionality should work seamlessly on the hub and the pods should get scheduled on the node with infra label and taints. No changes on managed cluster pods.

How to test:

1. Add nodeSelector to MCH:
spec:
  nodeSelector:
    node-role.kubernetes.io/infra: "

 2. Check Search CR to ensure the infra nodeSelector is propagated there.
 3. Check if Search pods are restarted with the new nodeSelector.
 4. If a matching node with infra label and taints is available, the new pods should get scheduled there. Else, they will remain pending.
    If there are no matching nodes, add infra label and taint to a node on hub cluster. 
    kubectl label nodes <node-name> node-role.kubernetes.io/infra=""
    kubectl taint nodes <node-name> node-role.kubernetes.io/infra=:NoSchedule
5. Check if all Search pods are running on the new node.

