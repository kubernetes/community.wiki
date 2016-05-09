# kubectl roadmap

**Owner:** @kubernetes/kubectl

**Label:** [component/kubectl](https://github.com/kubernetes/kubernetes/labels/component%2Fkubectl)

### Add new commands / subcommands / flags
* [Simplify support for multiple files](https://github.com/kubernetes/kubernetes/issues/24649)
  * [Recursive directory traversal](https://github.com/kubernetes/kubernetes/issues/19767)
  * Manifest that can specify multiple files / http(s) URLs
  * [Default manifest manifest](https://github.com/kubernetes/kubernetes/issues/3268) (aka Dockerfile or Makefile)
  * Unpack archive (tgz, zip) and then invoke “-f” on that directory
  * URL shortening via default URL prefix
* [Imperative `set` commands](https://github.com/kubernetes/kubernetes/issues/21648)
  * `kubectl set image`
* [Support `run --edit` and `create --edit`](https://github.com/kubernetes/kubernetes/issues/18064)
* More `kubectl create <sub-command>` ([original issue](https://github.com/kubernetes/kubernetes/issues/10495))
* [Support `--dry-run` for every mutation](https://github.com/kubernetes/kubernetes/issues/11488)
* kubectl commands aliases
  * [Allow user defined aliases for resources and commands](https://github.com/kubernetes/kubernetes/issues/18023)
  * [Suggest possibly matching kubectl commands](https://github.com/kubernetes/kubernetes/issues/25180)
* Improve `kubectl run`
  * Make generated objects more discoverable: suggest the user to do `kubectl get all` to see what's generated ([extend `all` to more resources](https://github.com/kubernetes/kubernetes/issues/22337))
  * [Make it optional to specify name (auto generate name from image)](https://github.com/kubernetes/kubernetes/issues/2643)
  * [Make `kubectl run --restart=Never` creates Pods (instead of Jobs)](https://github.com/kubernetes/kubernetes/issues/24533)
* Create commands/flags for common get + template patterns (e.g. getting service IP address)
* `kubectl sh`, an interactive shell that lists pods/containers to choose from, and then spawn a shell (default `/bin/sh`) into that container (a shortcut for `exec`ing into a container for debugging)
* [Implement `kubectl cp`](https://github.com/kubernetes/kubernetes/issues/13776) to copy files between containers and local for debugging
* [Implement `kubectl debug pod/name`](https://github.com/kubernetes/kubernetes/issues/23338#issuecomment-214495121) to aggregate logs across cluster components & search / filter 
* `kubectl rollout` 
  * [Add `kubectl rollout start` to show how to start a rollout](https://github.com/kubernetes/kubernetes/issues/25142)
  * [Add `kubectl rollout status`](https://github.com/kubernetes/kubernetes/issues/25235)

### Improve help / error messages / output 
* Make kubectl functionality more discoverable
  * [Overhaul kubectl help](https://github.com/kubernetes/kubernetes/issues/16089)
    * [Print "Usage" at the bottom](https://github.com/kubernetes/kubernetes/issues/7496)
    * Add keywords to help 
    * List valid resources for each command 
    * Make short description of each command more concrete; use the same language for each command 
    * Link to docs ([kubernetes.io/docs](http://kubernetes.io/docs))
    * [Update `kubectl help` descriptions and examples from docs](https://github.com/kubernetes/kubernetes/issues/25290)
    * [Suppress/hide global flags](https://github.com/kubernetes/kubernetes/issues/23402)
    * [Categorize kubectl commands or list them in alphabetical order](https://github.com/kubernetes/kubernetes/issues/21585)
    * [Implement search in `kubectl help`](https://github.com/kubernetes/kubernetes/issues/25234)
  * [Suggest next/alternative commands](https://github.com/kubernetes/kubernetes/issues/19736)
  * [Add a verbosity flag that explains all the things that it's doing](https://github.com/kubernetes/kubernetes/issues/25272)
  * Improve error messages (note that not all of these problems are in kubectl itself)
    * [when kubectl doesn’t know what cluster to talk to](https://github.com/kubernetes/kubernetes/issues/24420)
    * [non-existent namespace produces obscure error](https://github.com/kubernetes/kubernetes/issues/15542)
    * [line numbers with validation errors](https://github.com/kubernetes/kubernetes/issues/12231)
    * [malformed inputs produce misleading error messages](https://github.com/kubernetes/kubernetes/issues/9012)
    * [error messages for non-existent groups/types](https://github.com/kubernetes/kubernetes/issues/19530)
    * [lack of apiVersion/kind produces confusing error messages](https://github.com/kubernetes/kubernetes/issues/6439)
    * [update validation errors could be more informative](https://github.com/kubernetes/kubernetes/issues/8668)
    * [field validation errors could be more helpful](https://github.com/kubernetes/kubernetes/issues/10534)
    * [field errors should use json field names](https://github.com/kubernetes/kubernetes/issues/3084)
    * [no error for illegal scale](https://github.com/kubernetes/kubernetes/issues/11148)
    * [deletion timeout doesn't provide any details](https://github.com/kubernetes/kubernetes/issues/19427)
    * [service creation timeout doesn't provide any details](https://github.com/kubernetes/kubernetes/issues/4860)
    * [create secret with invalid data has obscure error message](https://github.com/kubernetes/kubernetes/issues/10309)
    * [--all-namespaces error is unclear](https://github.com/kubernetes/kubernetes/issues/15834)
    * [exec has unclear errors](https://github.com/kubernetes/kubernetes/issues/9944)
    * Improve jsonpath / gotemplate error messages (it's tricky to get the path just right)
* [Cleanup `kubectl get/describe` output](https://github.com/kubernetes/kubernetes/issues/20941)
  * [Clarify kubectl get/describe service output](https://github.com/kubernetes/kubernetes/issues/22702)
* Define canonical format for commands (we only have [kubectl convention for developers](https://github.com/deads2k/kubernetes/blob/create-guidelines/docs/devel/kubectl-conventions.md) now)
  * Suggest the format when commands do not conform (e.g. `kubectl delete service/name-1 service/name-2` could be `kubectl delete service name-1,name-2`)
  * Suggest resource type when not provide (e.g. `kubectl get my-pod-name` should suggest running `kubectl get pod/my-pod-name`)

### Bug fix
* Fix [apply](https://github.com/kubernetes/kubernetes/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Acomponent%2Fkubectl+label%3Akind%2Fbug+apply), [edit](https://github.com/kubernetes/kubernetes/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Acomponent%2Fkubectl+label%3Akind%2Fbug+edit), and [validate](https://github.com/kubernetes/kubernetes/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Acomponent%2Fkubectl+label%3Akind%2Fbug+validate) bugs

### Installation / Release
* `gcloud` should enable kubectl bash completion when installing `kubectl`
* We should also offer a pipe-to-sh solution for installing `kubectl`, which includes completion
* [Static build of kubectl for containers](https://github.com/kubernetes/kubernetes/issues/23708) ([we have the it](https://github.com/kubernetes/kubernetes/tree/master/examples/kubectl-container), but it's not part of the release)
* Make a kubectlshell in contrib and make bash completion part of it (ref [pythonshell](https://gist.github.com/bprashanth/9a3c8dfbba443698ddd960b8087107bf))
* Create a terminal based console, ref [docker console](https://github.com/dustinlacewell/console) ([video](https://www.youtube.com/watch?v=wSzZxbDYgtY))

### Others
* [Move functionality to server](https://github.com/kubernetes/kubernetes/issues/12143)
* [Eliminate round-trip conversion of API objects in kubectl](https://github.com/kubernetes/kubernetes/issues/3955)
* [Move preferences out of kubeconfig](https://github.com/kubernetes/kubernetes/issues/10693)
  * Enable/disable explanatory mode (see [kploy output](http://kubernetes.sh/kploy/))
  * Permanently disable warnings once displayed
  * Default labels as columns
  * Default `--record`, `--save-config`, etc.
* [Fix incomplete kubectl bash completion](https://github.com/kubernetes/kubernetes/issues/25287)
* [Overhaul cluster-related commands](https://github.com/kubernetes/kubernetes/issues/20605)
  * Implement `kubectl config list-contexts` to have an option list the available cluster names to switch
* ["kubectl-only Ubernetes": enabe kubectl to target any one of many clusters](https://github.com/kubernetes/kubernetes/issues/23492)

**Source:** [kubectl brainstorm](https://docs.google.com/document/d/1tPrTL5Fi8BjlIK_XwNz-W260ll2ZYflrdbtnwE1PQoE/edit?pli=1#)