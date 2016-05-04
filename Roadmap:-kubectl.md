# kubectl roadmap

**Owner:** @kubernetes/kubectl

**Label:** https://github.com/kubernetes/kubernetes/labels/component%2Fkubectl

* Make kubectl functionality more discoverable
  * [Overhaul kubectl help](https://github.com/kubernetes/kubernetes/issues/16089)
  * [Suggest next/alternative commands](https://github.com/kubernetes/kubernetes/issues/19736)
  * [Improve error messages](https://github.com/kubernetes/kubernetes/issues/24420)
  * Group kubectl commands [by function](https://github.com/kubernetes/kubernetes/issues/23402#issuecomment-200866975), or list them [in alphabetical order](https://github.com/kubernetes/kubernetes/issues/21585)
* [Simplify support for multiple files](https://github.com/kubernetes/kubernetes/issues/24649)
* [Move functionality to server](https://github.com/kubernetes/kubernetes/issues/12143)
* [Imperative "set" commands](https://github.com/kubernetes/kubernetes/issues/21648)
* Fix apply, edit, and validate bugs
* [Support run and create --edit](https://github.com/kubernetes/kubernetes/issues/18064)
* [Cleanup kubectl get/describe output](https://github.com/kubernetes/kubernetes/issues/20941)
* [Move preferences out of kubeconfig](https://github.com/kubernetes/kubernetes/issues/10693)
* [Overhaul cluster-related commands](https://github.com/kubernetes/kubernetes/issues/20605)
* kubectl commands aliases
  * [Allow user defined aliases for resources and commands](https://github.com/kubernetes/kubernetes/issues/18023)
  * Suggest or redirect possibly matching kubectl commands
  * `kubectl apropos` to search in kubectl man pages 