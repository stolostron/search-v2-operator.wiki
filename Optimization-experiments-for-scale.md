# Optimization experiments that have been discarded.


### 1. Batch small collector requests in fewer transactions.
**Hypothesis:** Batching small changes in the same transaction would reduce total transactions and indexing cost.   
**Conclusion:** After testing with 100+ simulated clusters, we didn't observe any improvement. It added a significant lag for small deployments.  
**References:** [Jira](https://redhat.atlassian.net/browse/ACM-47731) [PR](https://github.com/stolostron/search-indexer/pull/751)  

### 2. 