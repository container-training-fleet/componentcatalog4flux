# componentcatalog4flux
A catalog of components ready to deploy with Flux.  

In your Flux GitOps configuration,

- add a `GitRepository` resource targetting the current repository
- and then, add a `kustomization` resource for each and every component you want to add from one of these repository `/k8s/flux/*` subfolders.

Tested on both :

- **Scaleway** `Kapsule` managed Kubernetes cluster,
- on premises `K0s` cluster
- and `Talos` cluster

