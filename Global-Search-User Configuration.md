## Global Search user privileges:
 The user who has access to Global Hub Search Console is assumed to have access to view all the resources in the Global Hub and its corresponding leaf hubs and their managed clusters.

The `global-search-user` cluster role exists on all ACM hubs and gives access to all managed cluster resources attached to that hub.
Creating a user bound to this role (by adding a cluster role binding), will enable the user to Search for and view all the managed cluster resources.