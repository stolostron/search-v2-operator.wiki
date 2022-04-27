# Overview
Red Hat Advanced Cluster Management makes it easy for users to create and manage a large number of Kubernetes clusters. The search feature helps users easily find, access, and edit resources in the managed clusters from a central place.

# Architecture Diagram

```
TODO: Add updated architecture diagram here.
```

## Components

### Database
- PostgreSQL

### Collector
- Deployed on each managed cluster.
- Discovers K8s resources dynamically. (ie. kubectl api-resources) and watches for updates.
  - CLI equivalent: `oc api-resources`
  - CLI equivalent: `oc get <resource> --all-namespaces --watch`
- Will queue events for a short period (target is < 5 seconds) to optimize network requests.
- Computes relationships for resources within the cluster.

### Indexer
- Receives data from the collectors and writes to the database.
- Watches resources in the hub cluster (e.g. clusters, applications, policies).
- Computes multi-cluster relationships (ie. Applications).
- Keeps track of activity from connected collectors.

### Search API
- Provides an API to query the data.
- Enforces RBAC, each user will only see resources they have been authorized to access.
