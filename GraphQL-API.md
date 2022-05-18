The Search API is a GraphQL endpoint. The GraphQL schema is self documented and could be accessed by any client like Postman. Our deployment includes the Playground client that could be enabled for development purposes.

## Enable Playground and configure access
At this point we assume that you have installed the Search operator on your cluster.

1. Pause the operator
    ```
    oc annotate search search-v2-operator search-pause=true
    ```
    
2. Set the environment `PLAYGROUND_MODE=true`
    ```
    oc set env deployment/search-api -n open-cluster-management PLAYGROUND_MODE=true   
    ```
3. Create a route to access from outside the cluster.
    ```
    oc create route passthrough search-api --service=search-search-api -n open-cluster-management
    ```
4. Open the route in your browser.
    ```
    PLAYGROUND_URL=https://$(oc get route search-api -o custom-columns=Route:.spec.host --no-headers)/playground
    open $PLAYGROUND_URL
    ```



## Authentication
The Search API is protected using kubernetes authentication. You must add your OCP API token in the Authentication header on Playground.

<img width="1540" alt="image" src="https://user-images.githubusercontent.com/4671325/169149858-ee89832e-1094-446a-961e-1f239df5ad5e.png">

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