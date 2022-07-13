Data obtained running Locust jobs on cluster. All response times are in milliseconds.
Here, the api uses materialized view (MV) with 3 indexes for reltionship queries - composite unique index(on sourceid, destid, edgetype) and index on sourceid and  destid
# July 11

## User queries (search-api)

- 5 users (5 new per second)
- LIMIT of 1000 resources

### With 100 small managed clusters on Postgres DB (July 11)
Environment - operation |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP2 storage**                  ||||||
searchByCount             |  84|     0(0.00%) |    525|     220|    1344|    460 |    0.17|       0.00
searchByFilter            |  81|     0(0.00%) |   1412|     994|    2502|   1400 |    0.16|       0.00
searchByKeyword           |  70|     0(0.00%) |   2361|    1404|    4117|   2200 |    0.14|       0.00
searchComplete            |  77|     0(0.00%) |    569|     328|    1477|    490 |    0.15|       0.00
searchRelatedCount        |  78|     0(0.00%) |   4710|    3310|    7345|   4600 |    0.16|       0.00
searchRelatedItems        |  77|     0(0.00%) |   4746|    3245|    6836|   4700 |    0.15|       0.00
**Aggregated**            | 467|     0(0.00%) |   2356|     220|    7345|   1700 |    0.94|       0.00


### Increased shared buffer to 128MB
Environment - operation |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP2 storage**                  ||||||
searchByCount              | 113 |    0(0.00%) |    300 |    212|     659|    280 |    0.23|        0.00
searchByFilter             | 146 |    0(0.00%) |    123 |     65|     550|     91 |    0.29|        0.00
searchByKeyword            | 126 |    0(0.00%) |    179 |    120|     705|    150 |    0.25|        0.00
searchComplete             | 118 |    0(0.00%) |    337 |    281|     691|    310 |    0.24|        0.00
searchRelatedCount         | 156 |    0(0.00%) |    283 |     69|     957|    270 |    0.31|        0.00
searchRelatedItems         | 130 |    0(0.00%) |    264 |     72|     740|    260 |    0.26|        0.00
**Aggregated**             | 789 |    0(0.00%) |    244 |     65|     957|    250 |    1.58|        0.00



### With gp2 PVC - with shared buffer shared buffer 128MB
Environment - operation |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP2 storage**                  |x|x|x|x|x|
searchByCount              | 126|  0(0.00%) |    292|    195|     533|   260 |    0.25|  0.00
searchByFilter             | 115|  0(0.00%) |    246|     77|     759|   230 |    0.23|  0.00
searchByKeyword            | 147|  0(0.00%) |    160|    114|     666|   140 |    0.29|  0.00
searchComplete             | 136|  0(0.00%) |    321|    258|     876|   290 |    0.27|  0.00
searchRelatedCount         | 127|  0(0.00%) |    294|    223|     681|   260 |    0.25|  0.00
searchRelatedItems         | 118|  0(0.00%) |    291|    223|     646|   270 |    0.24|  0.00
**Aggregated**             | 769|  0(0.00%) |    265|     77|     876|   260 |    1.54|  0.00

### With gp2 PVC - with shared buffer shared buffer 128MB; 600 clusters (2M records)

Environment - operation |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP2 storage**                  |x|x|x|x|x|
searchByCount              |  98| 0(0.00%) |   2063| 1184 | 5492| 1800 |    0.20 |  0.00
searchByFilter             | 131| 0(0.00%) |    146|   74 |  628|  100 |    0.26 |  0.00
searchByKeyword            | 101| 0(0.00%) |    233|  119 | 1105|  160 |    0.20 |  0.00
searchComplete             | 115| 0(0.00%) |   2060| 1487 | 3820| 1800 |    0.23 |  0.00
searchRelatedCount         | 104| 0(0.00%) |    442|  222 | 1669|  320 |    0.21 |  0.00
searchRelatedItems         |  98| 0(0.00%) |    400|  231 | 1247|  310 |    0.20 |  0.00
**Aggregated**             | 647| 0(0.00%) |    876|   74 | 5492|  360 |    1.29 |  0.00

### With gp2 PVC - with shared buffer shared buffer 128MB; 600 clusters (2M records)
#### 20 users (20 new per second)
Environment - operation |# reqs |# fails |   Avg  | Min | Max |Median | req/s | failures/s
-------------------------------- |------ |------  |------- |---- |-----|-------|-------|------------
**GP2 storage**                  |x|x|x|x|x|
searchByCount             | 218| 0(0.00%) |   8212| 2805|  19322|  7600 | 0.44|0.00
searchByFilter            | 210| 0(0.00%) |   1962|   84|  10988|  1700 | 0.42|0.00
searchByKeyword           | 212| 0(0.00%) |   2255|  164|   7412|  1800 | 0.42|0.00
searchComplete            | 227| 0(0.00%) |   7664| 2108|  15849|  7400 | 0.46|0.00
searchRelatedCount        | 221| 0(0.00%) |   3558|  419|  16920|  3300 | 0.44|0.00
searchRelatedItems        | 221| 0(0.00%) |   3700|  248|  13461|  3300 | 0.44|0.00
**Aggregated**            |1309| 0(0.00%) |   4602|   84|  19322|  3800 | 2.62|0.00



Here, the worst performing queries either use ILIKE compariosn for case-insensitive comparison on property KIND or is querying a property with no index.

SearchComplete Query: SELECT DISTINCT "data"->>'name' FROM "search"."resources" WHERE ("data"->>'name' IS NOT NULL) ORDER BY "data"->>'name' ASC LIMIT 1000

searchByCount Query: SELECT COUNT("uid") FROM "search"."resources" WHERE ("data"->>'kind' ILIKE ANY ('{"Pod"}'))


Recommendation: Use materialized view with index on sourceid, destid instead of view (current) for relations query. We can read concurrently from the materialized view while it is updating.
Unknown: Cost of refreshing materialized views when underlying table is updated. 