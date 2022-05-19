The Search API is a GraphQL endpoint. The GraphQL schema is self documented and could be accessed by any client like Postman. Our deployment includes the Playground client that could be enabled for development purposes.

## Enable Playground and configure access
At this point you should have installed the Search operator on your OpenShift cluster.

```
# 1. Pause the operator.
oc annotate search search-v2-operator search-pause=true
    
# 2. Enable Playground on the API deployment.
oc set env deployment/search-api -n open-cluster-management PLAYGROUND_MODE=true   

# 3. Create a route to access the API from outside the cluster.
oc create route passthrough search-api --service=search-search-api -n open-cluster-management

# 4. Open Playground from your browser.
PLAYGROUND_URL=https://$(oc get route search-api -o custom-columns=Route:.spec.host --no-headers -n open-cluster-management)/playground
echo "Open Playground from your browser: $PLAYGROUND_URL"

```



## Authentication
The Search API is protected using kubernetes authentication. You must add your OCP API token in the Authorization header on Playground.

<img width="1539" alt="image" src="https://user-images.githubusercontent.com/4671325/169152609-fa5dcec8-ea87-438b-8273-3dc434d4ae85.png">

Obtain your OCP API token:
- From the CLI:
```
oc whoami -t
```
- From web browser:
```
Go to https://oauth-openshift.apps.{{your-ocp-cluster-url}}/oauth/token/request
```

## Sample Queries

1. Search for deployments:  
    Query:
    ```
    query mySearch($input: [SearchInput]) {
        searchResult: search(input: $input) {
        		items
            }
    }
    ```
    Variables:  
    ```
    {"input":[
        {
            "keywords":[],
            "filters":[
                {"property":"kind","values":["Deployment"]}],
            "limit":10
        }
    ]}
    ```
    Result:
    <img width="1916" alt="image" src="https://user-images.githubusercontent.com/4671325/169153585-21aaf264-bd79-4971-9195-46bc3c90a7f8.png">

