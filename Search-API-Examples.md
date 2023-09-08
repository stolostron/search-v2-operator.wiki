
Sample search API queries using [curl](https://curl.se/).
For additional information check the topic [Search Query API](https://github.com/stolostron/search-v2-operator/wiki/Search-Query-API)

## Setup

1. Create a route to the search API on your cluster and gather the URL and Kubernetes user token.
    ```
    oc create route passthrough search-api --service=search-search-api -n open-cluster-management
    export URL="https://$(oc get route search-api -n open-cluster-management | awk 'NR==2' |awk '{print $2;}')/searchapi/graphql"
    export TOKEN=$(oc whoami -t)
    export URL=https://localhost:4010/searchapi/graphql  
    ```
2. (Optional) The samples below use [jq](https://jqlang.github.io/jq/) to format the JSON response

## Examples

### Search for resources with the label "app=search" [label:app=search]
```
curl --insecure --location \
--request POST $URL \
--header "Authorization: Bearer $TOKEN" --header 'Content-Type: application/json' \
--data-raw '{"query":"query q($input: [SearchInput]) { search(input: $input) { items } }","variables":{"input":[{"keywords":[],"filters":[{"property":"label","values":["app=search"]}], "limit":100}]}}' | jq
```

### Search resources related to any resource with the label "app=search" [label:app=search]
```
curl --insecure --location \
--request POST $URL \
--header "Authorization: Bearer $TOKEN" --header 'Content-Type: application/json' \
--data-raw '{"query":"query q($input: [SearchInput]) { search(input: $input) { related { kind count items } } }","variables":{"input":[{"keywords":[],"filters":[{"property":"label","values":["app=search"]}], "limit":100}]}}' | jq
```

### Search for Secrets related to resources with the label "app=search"
```
curl --insecure --location \
--request POST $URL \
--header "Authorization: Bearer $TOKEN" --header 'Content-Type: application/json' \
--data-raw '{"query":"query q($input: [SearchInput]) { search(input: $input) { related { kind count items } } }","variables":{"input":[{"relatedKinds":["Secret"], "keywords":[],"filters":[{"property":"label","values":["app=search"]}], "limit":100}]}}' | jq
```

### Search for Pods [kind:Pod]

```
curl --insecure --location \
--request POST $URL \
--header "Authorization: Bearer $TOKEN" --header 'Content-Type: application/json' \
--data-raw '{"query":"query searchResultItems($input: [SearchInput]) {\n    searchResult: search(input: $input) {\n        items\n        }\n    }\n","variables":{"input":[{"keywords":[],"filters":[{"property":"kind","values":["Pod"]}],"limit":100}]}}'
```


### Search for any resource containing the keyword "apple"
```
curl --insecure --location \
--request POST $URL \
--header "Authorization: Bearer $TOKEN" \
--header 'Content-Type: application/json' \
--data-raw '{"query":"query searchResultItems($input: [SearchInput]) {\n    searchResult: search(input: $input) {\n        items\n        }\n    }\n","variables":{"input":[{"keywords":["apple"],"filters":[],"limit":100}]}}'
```

### Search for ConfigMaps [kind:ConfigMap]
```
curl --insecure --location \
--request POST $URL \
--header "Authorization: Bearer $TOKEN" \
--header 'Content-Type: application/json' \
--data-raw '{"query":"query searchResultItems($input: [SearchInput]) {\n    searchResult: search(input: $input) {\n        items\n        }\n    }\n","variables":{"input":[{"keywords":[],"filters":[{"property":"kind","values":["ConfigMap"]}],"limit":100}]}}'
```

