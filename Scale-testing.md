
We use [locust.io](http://www.locust.io) to simulate a large number of requests. Follow the [install instructions from locust.io](https://docs.locust.io/en/stable/installation.html)
 
### Simulating managed clusters
1. Expose route to search-indexer pod on your cluster.
2. Clone the search-indexer project.
3. Update make target `test-scale-ui`, change localhost to the indexer route.

### Simulating end users
TBD