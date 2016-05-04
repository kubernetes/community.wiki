# kubectl roadmap

**Owner:** @kubernetes/kubectl

**Label:** https://github.com/kubernetes/kubernetes/labels/component%2Fkubectl

### Add new commands / subcommands / flags
* [Simplify support for multiple files](https://github.com/kubernetes/kubernetes/issues/24649)
* [Imperative `set` commands](https://github.com/kubernetes/kubernetes/issues/21648)
* [Support `run --edit` and `create --edit`](https://github.com/kubernetes/kubernetes/issues/18064)
* More `kubectl create <sub-command>`
* [Support `--dry-run` for every mutation](https://github.com/kubernetes/kubernetes/issues/11488)
* kubectl commands aliases
  * [Allow user defined aliases for resources and commands](https://github.com/kubernetes/kubernetes/issues/18023)
  * Suggest or redirect possibly matching kubectl commands
  * `kubectl apropos` to search in kubectl man pages 

### Improve help / error messages / output 
* Make kubectl functionality more discoverable
  * [Overhaul kubectl help](https://github.com/kubernetes/kubernetes/issues/16089)
  * [Suggest next/alternative commands](https://github.com/kubernetes/kubernetes/issues/19736)
  * Improve error messages
    * [when kubectl doesn’t know what cluster to talk to](https://github.com/kubernetes/kubernetes/issues/24420)
  * Group kubectl commands [by function](https://github.com/kubernetes/kubernetes/issues/23402#issuecomment-200866975), or list them [in alphabetical order](https://github.com/kubernetes/kubernetes/issues/21585)
* [Cleanup `kubectl get/describe` output](https://github.com/kubernetes/kubernetes/issues/20941)
* Improve kubectl help messages
  * Add keywords to help 
  * List valid resources for each command 
  * Make short description (that will show in kubectl help) of each command more concrete (most of them are too abstract); use the same language for each command 
  * Link to docs (kubernetes.io/docs)

### Bug fix
* Fix apply, edit, and validate bugs

### Others
* [Move functionality to server](https://github.com/kubernetes/kubernetes/issues/12143)
* [Move preferences out of kubeconfig](https://github.com/kubernetes/kubernetes/issues/10693)
* [Overhaul cluster-related commands](https://github.com/kubernetes/kubernetes/issues/20605)
