Data obtained running Locust tests from Jorge's laptop/home.

# July 1

## Data ingestion (search-indexer)
- 20 small clusters with 5k resources. (2 new per second)
- Initial load, only local cluster added before.


Environment                         |# reqs | # fails |  Avg   | Min | Max |Median | req/s | failures/s
----------------------------------- |------ | ------  |------- |---- |-----|-------|-------|------------
**GP3 storage**                     | 20    |0(0.00%) | 1111   | 736 |1418 | 1100  | 1.98  |  0.00                                                                           
.                                   | 100   | 0(0.00%)| 1240   | 844 |3574 | 1200  | 1.98  |  0.00



## User queries (search-api)

- 10 users (1 new per second)
- LIMIT of 1000 resources

Environment                         |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
----------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP3 storage**                     ||||||
. . op=searchByCount                |38     |0(0.00%)| 234    |123  | 848 | 190   | 0.48  |  0.00
. . op=searchByFilter               |29     |0(0.00%)| 181    |86   | 386 | 130   | 0.37  |  0.00
. . op=searchByKeyword              |34     |0(0.00%)| 310    | 167 | 956 | 250   | 0.43  |  0.00
. . op=searchComplete               |33     |0(0.00%)| 216    |131  | 721 | 180   | 0.42  |  0.00
. . op=searchRelatedCount           |36     |0(0.00%)| 395    |242  | 679 | 360   | 0.46  |  0.00
. . op=searchRelatedItems           |34     |0(0.00%)| 2730   |2228 |3930 | 2600  | 0.43  |  0.00
**Aggregated - GP3 storage**        |204    |0(0.00%)| 681    |86   |3930 | 260   | 2.60  |  0.00