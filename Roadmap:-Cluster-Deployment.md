There is no one-size-fits-all solution for cluster deployment and management (e.g., upgrades). There's a spectrum of possible solutions, each with different tradeoffs:
* opinionated solution (easier to use for a narrower solution space) vs. toolkit (easier to adapt and extend)
* understandability (easier to modify) vs. configurability (addresses a broader solution space without coding)

## Single-node laptop/development cluster

Should be sufficient to kick the tires for most examples and for local development.

https://github.com/kubernetes/minikube

## Portable multi-node cluster reference implementation

* https://github.com/kubernetes/kubernetes/blob/master/docs/proposals/cluster-deployment.md

## Cluster-building toolkit

We also need to adequately document how to configure our components. An architectural diagram (like the one we use in our presentations) would help, too.


See:
* https://github.com/kubernetes/kubernetes/labels/area%2Fbootstrapping
* https://github.com/kubernetes/kubernetes/labels/area%2Fcluster-lifecycle
* https://github.com/kubernetes/kube-deploy
* https://github.com/kubernetes/kubernetes-anywhere
