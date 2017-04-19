# Deployment roadmap

[Deployment](http://kubernetes.io/docs/user-guide/deployments/) is an API that supports declarative updates of fungible replicas. If you'd like to contribute, please take a look at the [original proposal](https://github.com/kubernetes/kubernetes/blob/master/docs/proposals/deployment.md) and corresponding [kubectl proposal](https://github.com/kubernetes/kubernetes/blob/master/docs/proposals/deploy.md).

Owner: [@kubernetes/sig-apps-feature-requests](https://github.com/orgs/kubernetes/teams/sig-apps-feature-requests)

Label: [area/workload-api/deployment](https://github.com/kubernetes/kubernetes/labels/area%2Fworkload-api%2Fdeployment)

Underway:
* [Migration to a stable hashing algorithm](https://github.com/kubernetes/kubernetes/issues/29735)

Would like to get to soon:
* [Auto-pause](https://github.com/kubernetes/kubernetes/issues/11505)
* [ConfigMap rollout](https://github.com/kubernetes/kubernetes/issues/22368)
* [Infant-mortality detection](https://github.com/kubernetes/kubernetes/issues/18568)
* [User-defined strategies](https://github.com/kubernetes/kubernetes/issues/14510)
* [Consider renaming `undo` to `rollback`](https://github.com/kubernetes/kubernetes/issues/25236)

Other possibilities:
* [Automatic rollback](https://github.com/kubernetes/kubernetes/issues/23211)
* [Hooks](https://github.com/kubernetes/kubernetes/issues/14512)
* [Rolling restart](https://github.com/kubernetes/kubernetes/issues/13488)
* [In-place updates](https://github.com/kubernetes/kubernetes/issues/9043)
* [GA requirements](https://github.com/kubernetes/kubernetes/issues/20130)