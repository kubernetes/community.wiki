There is no one-size-fits-all solution for cluster deployment and management (e.g., upgrades). There's a spectrum of possible solutions, each with different tradeoffs:
* opinionated solution (easier to use for a narrower solution space) vs. toolkit (easier to adapt and extend)
* understandability (easier to modify) vs. configurability (addresses a broader solution space without coding)

Some useful points in the spectrum are described below. 

There are a number of tasks/features/changes that would be useful to multiple points in the spectrum. We should prioritize them, since they would enable multiple solutions.

See also:
* https://github.com/kubernetes/kubernetes/labels/area%2Fbootstrapping
* https://github.com/kubernetes/kubernetes/labels/area%2Fcluster-lifecycle

## Single-node laptop/development cluster

Should be sufficient to kick the tires for most examples and for local development. Should be dead simple to use and highly opinionated rather than configurable.

**In progress.**

See also:
* https://github.com/kubernetes/minikube

## Portable multi-node cluster understandable reference implementation

For people who want to get Kubernetes running painlessly on an arbitrary set of machines -- any cloud provider (or bare metal), any OS distro, any networking infrastructure. Porting work should be minimized via separation of concerns and ease of modification. Not intended to be highly optimized, but the cluster should be reliable.

To facilitate this, we aim to provide an understandable, declarative, decoupled infrastructure provisioning implementation and a portable cluster bootstrapping implementation.

**In progress.**

See also:
* https://github.com/kubernetes/kubernetes/blob/master/docs/proposals/cluster-deployment.md
* [Bootstrap API](https://github.com/kubernetes/kubernetes/issues/5754)
* [Dockerize](https://github.com/kubernetes/kubernetes/issues/246) all the components in order to achieve OS-distro independence
* [Self-host](https://github.com/kubernetes/kubernetes/issues/18735) as much as possible, such as using Deployment, DaemonSet, [ConfigMap](https://github.com/kubernetes/kubernetes/issues/1627)
  * [Kubelet checkpointing](https://github.com/kubernetes/kubernetes/issues/489) in order to reliably run control-plane components without static pods
* Adopt a default network overlay

Starting points:
* https://github.com/kubernetes/kube-deploy/tree/master/min-turnup
* https://github.com/kubernetes/kubernetes-anywhere
* https://github.com/Capgemini/kubeform

## Cluster-building toolkit

For people starting from scratch:
http://kubernetes.io/docs/getting-started-guides/scratch/

**In progress.**

AIs:
* Finish [converting components to use configuration files rather than command-line flags](https://github.com/kubernetes/kubernetes/issues/12245)
* Facilitate [managing that configuration using ConfigMap](https://github.com/kubernetes/kubernetes/issues/1627)
* Adequately document how to configure our components. 
* An architectural diagram (like the one we use in our presentations) would help, too.
* APIs for reusable building blocks, such as [TLS bootstrap](https://github.com/kubernetes/kubernetes/issues/18112), [certificate signing for addons](https://github.com/kubernetes/kubernetes/issues/11725), [teardown](https://github.com/kubernetes/kubernetes/issues/4630)

## Highly configurable solution

Support all commonly desired configurations, such as:
* cloud provider (including bare metal)
* OS distro
* cluster size
* master and worker node configurations
* networking solution and parameters (e.g., CIDR)
* container runtime (Docker or rkt) and its configuration
* monitoring solutions
* logging solutions
* ingress controller
* image registry
* IAM
* HA
* multi-zone
* K8s component configuration

## Cluster as a service

Easy to use, robust, and potentially highly optimized, but therefore also highly opinionated and not very portable nor easy to extend/adapt/change.

**In progress.**

Examples:
* GKE
* NavOps Launch?
* https://github.com/kubernetes/kube-deploy/tree/master/upup?