
We use [locust.io](http://www.locust.io) to simulate a large number of requests. Follow the [install instructions from locust.io](https://docs.locust.io/en/stable/installation.html)
 
### Simulating managed clusters
1. Create route to the search-indexer service on your cluster.
    ```
    oc create route passthrough search-indexer --service=search-indexer -n open-cluster-management    
    ```
2. Clone the [search-indexer](https://github.com/stolostron/search-indexer) project.
3. Update make target `test-scale-ui`, change localhost to the indexer route.

### Simulating end users
1. Create route to the search-api service on your cluster.
    ```
    oc create route passthrough search-api --service=search-search-api -n open-cluster-management
    ```
2. Clone the [search-v2-api](https://github.com/stolostron/search-v2-api) project.
3. **TBD - locust tests have not been created yet.**