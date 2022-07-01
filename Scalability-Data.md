Data obtained running Locust tests from Jorge's laptop/home.

# July 1

## Data ingestion (search-indexer)
- Initial load, only local cluster added before.
- Small clusters with 5k resources. (2 new per second)

Environment                         |# reqs | # fails |  Avg   | Min | Max |Median | req/s | failures/s
----------------------------------- |------ | ------  |------- |---- |-----|-------|-------|------------
**GP3**                             | 20    | 0(0.00%)| 1111   | 736 |1418 | 1100  | 1.98  |  0.00                                                                           
**GP3**                             | 100   | 0(0.00%)| 1240   | 844 |3574 | 1200  | 1.98  |  0.00
**IO2 (20000 IOPS)**                | 20    | 0(0.00%)| 983    | 721 |1396 | 910   | 1.99  |  0.00
**IO2 (20000 IOPS)**                | 100   | 0(0.00%)| 2849   | 733 |14882| 1200  | 1.98  |  0.00


## User queries (search-api)

- 10 users (1 new per second)
- LIMIT of 1000 resources

### With 20 small managed clusters
Environment - operation          |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP3 storage**                  ||||||
gp3 - searchByCount              |38     |0(0.00%)| 234    |123  | 848 | 190   | 0.48  |  0.00
gp3 - searchByFilter             |29     |0(0.00%)| 181    |86   | 386 | 130   | 0.37  |  0.00
gp3 - searchByKeyword            |34     |0(0.00%)| 310    | 167 | 956 | 250   | 0.43  |  0.00
gp3 - searchComplete             |33     |0(0.00%)| 216    |131  | 721 | 180   | 0.42  |  0.00
gp3 - searchRelatedCount         |36     |0(0.00%)| 395    |242  | 679 | 360   | 0.46  |  0.00
gp3 - searchRelatedItems         |34     |0(0.00%)| 2730   |2228 |3930 | 2600  | 0.43  |  0.00
**gp3 - Aggregated**             |204    |0(0.00%)| 681    |86   |3930 | 260   | 2.60  |  0.00

### With 100 small managed clusters

Environment - operation          |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP3 storage**                  ||||||
gp3 - searchByCount              |35     |0(0.00%)| 1101   | 173 | 6294 | 660  | 0.17   | 0.00
gp3 - searchByKeyword            |34     |0(0.00%)| 625    | 272 | 2867 | 450  | 0.18   | 0.00
gp3 - searchComplete             |37     |0(0.00%)| 1406   | 404 | 4713 | 1100 | 0.19   | 0.00
gp3 - searchRelatedCount         |40     |0(0.00%)| 11177  | 4259| 23247| 9100 | 0.21   | 0.00
gp3 - searchRelatedItems         |29     |0(0.00%)| 20246  | 8411| 47242| 16000| 0.15   | 0.00
**gp3 - Aggregated**             |207    |0(0.00%)| 5947   | 173 | 47242| 1800 | 1.08   | 0.00