# ReplicaSet (and ReplicationController) roadmap

A [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) ensures that a specified number of pod “replicas” are running at any one time. In other words, a ReplicaSet makes sure that a pod or homogeneous set of pods are always up and available.

Owner: [@kubernetes/sig-apps-feature-requests](https://github.com/orgs/kubernetes/teams/sig-apps-feature-requests)

Label: [area/workload-api/replicaset](https://github.com/kubernetes/kubernetes/labels/area%2Fworkload-api%2Freplicaset)

Underway:
* Graceful degradation

TODO:
* [Several issues](https://github.com/kubernetes/kubernetes/issues/14961)
* [Performance](https://github.com/kubernetes/kubernetes/issues/25563)
* [Eliminate expectations](https://github.com/kubernetes/kubernetes/issues/22061)
* [Bulk quota](https://github.com/kubernetes/kubernetes/issues/25146)
* Unify RC and RS storage and auto-convert between compatible RSes and RCs