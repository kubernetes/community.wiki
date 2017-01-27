Note: This page is obsolete and will be removed. Please see instead the [Contributor Experience README](https://github.com/kubernetes/community/blob/master/sig-contribx/README.md).

[Doc with early (2015) ideas](https://docs.google.com/document/d/1Z_yfylLugXpE8RchHxKCXl_6esyywyxyF939v22ARjU/edit#)

Owner: kubernetes-wg-contribex@googlegroups.com

Developing and sustaining a healthy community of contributors is critical to scaling the project and growing the ecosystem. We need to ensure our contributors are happy and productive, we need to break the [commit-rate ceiling we hit in July 2015](https://github.com/kubernetes/kubernetes/graphs/contributors), and we need to get the monotonically growing PR merge latency and numbers of open PRs and issues under control. 

Big problems include:
* Too many notifications, which are insufficiently targeted and have too little context, as well as missing notifications for important events
* [Too-coarse ACLs](https://github.com/kubernetes/contrib/issues/1908)
* Too many flaky tests
* Excessive PR rebases
* Inadequate PR reviewer assignment and processes, with too small a reviewer pool
* Lack of a sustainable approach to issue management (we have 3500 open issues, with over 100 new ones each week)
* Lack of processes for growing leadership within the community
* Trying to maintain a large monorepo in github, which is intended for small repos and teams
* Lack of clear, clean support for building atop Kubernetes 
* Insufficient project-wide (cross-SIG) communication and coordination
  * Need to make [slackarchive](http://kubernetes.slackarchive.io/kubernetes-dev) more discoverable

**Bold** issues are underway.

## Developer experience

* **[Supported client libraries in Python, Ruby, Javascript, and Java, and enable orchestrators](https://github.com/kubernetes/kubernetes/issues/22405)**
  * **[Swagger 2.0, bug fixes, and extensions](https://github.com/kubernetes/kubernetes/issues/25716)**
  * [Fix Swagger bugs and omissions](https://github.com/kubernetes/kubernetes/issues/25716)
* Supported Go client library
  * [Versioned clients](https://github.com/kubernetes/kubernetes/issues/4874)
  * [Versioned API objects should be a self-contained package](https://github.com/kubernetes/kubernetes/issues/7584)
  * [Make it easy to include Kubernetes client in another codebase](https://github.com/kubernetes/kubernetes/issues/5660)
  * ~~[Move Go client to its own repo](https://github.com/kubernetes/kubernetes/issues/28559)~~
  * [Kubernetes components should use versioned clients](https://github.com/kubernetes/kubernetes/issues/20193)
  * [Package kubectl as reusable library](https://github.com/kubernetes/kubernetes/issues/7311)
  * [Simplify sound usage of the API, from a distributed-systems perspective](https://github.com/kubernetes/kubernetes/issues/30698)

## Tooling

* **~~[CNCF CLA](https://github.com/kubernetes/kubernetes/issues/27796)~~**
* **[Fix test and rebase issues](https://docs.google.com/document/d/1jnGRrZymgnXoVUNnZVER_TOKH_Z11VvsKxlLxU1gg0A/edit#)**
  * [Umbrella issue](https://github.com/kubernetes/kubernetes/issues/24753)
  * ~~**[Stop checking in generated code into the kubernetes repo](https://github.com/kubernetes/kubernetes/issues/8830)**~~
  * **[Stop checking in generated docs into the kubernetes repo](https://github.com/kubernetes/kubernetes/issues/26205)**
* PR and issue automation
  * [PR workflow definition](https://docs.google.com/document/d/194MGgJHlm4ovXtvzvkjzzBZG_v47d95nsjuuaUe1Log/edit?ts=57929ed1#heading=h.h8u91v47whwa)
  * ~~**[Automatically stage and render docs PRs (using jekyll)](https://github.com/kubernetes/kubernetes.github.io/issues/1060)**~~
  * **[Finish OWNERS and distinguish approvers from reviewers](https://github.com/kubernetes/contrib/issues/1389)**
    * Unify OWNERS and the [list of feature owners](https://github.com/kubernetes/kubernetes/wiki)
  * **[PR Workflow and automation](https://github.com/kubernetes/contrib/issues/869)**
    * [Labels should reflect current state](https://github.com/kubernetes/kubernetes/issues/30034)
  * **[Reassign PRs if it doesn't get a review](https://github.com/kubernetes/contrib/issues/1422)**
  * [Automatic label application](https://github.com/kubernetes/kubernetes/issues/24169)
  * [Tie github notifications to labels](https://github.com/kubernetes/contrib/issues/1390)
  * [Detect new contributors](https://github.com/kubernetes/contrib/issues/1090)
  * ~~[Make it easier to update the testing whitelist](https://github.com/kubernetes/kubernetes/issues/29405)~~
  * Command for assigning/re-assigning PRs and issues
  * **[Optimize the bot so we can do more](https://github.com/kubernetes/contrib/issues/1406)**
  * Associate all code, tests, docs, etc. with some SIG
  * ~~**[Issue auto-categorization](https://github.com/kubernetes/kubernetes/issues/24555)**~~
  * ~~**[Automatically add retest-not-required](https://github.com/kubernetes/contrib/issues/915)**~~
* Automatically unassign inactive issues
* **[kubernetes.github.io automation](https://github.com/kubernetes/kubernetes.github.io/issues?q=is%3Aopen+is%3Aissue+label%3AAutomation)**
* **[Evaluate Docker's processes and tools](https://github.com/kubernetes/contrib/issues/1219)**
* **[PR and issue templates](https://github.com/kubernetes/kubernetes/issues/21437)**
* [Release automation](https://docs.google.com/document/d/1OhAjw5YIb_Z0z9-r5QiVovjF1BDOzfo45CgcptVfTgI/edit?ts=57804a39#heading=h.cb3g32ipq9z2)
* Dashboards
  * [PR metrics dashboard](https://github.com/kubernetes/contrib/issues/1096)
  * **[Contributor leaderboard](https://github.com/kubernetes/contrib/issues/1029)**
  * [Test owner dashboard](https://github.com/kubernetes/kubernetes/issues/24759)
  * [Measure build time](https://github.com/kubernetes/kubernetes/issues/3120)
  * Stackoverflow dashboard of unanswered questions
  * ~~**[Personal PR activity dashboards](https://github.com/kubernetes/contrib/issues/1413)**~~
* [Run pre-commit checkers as tests instead](https://github.com/kubernetes/kubernetes/issues/15630)
* [golint](https://github.com/kubernetes/kubernetes/pull/27911)
* [Recommend a github CLI](https://github.com/kubernetes/contrib/issues/1229)
* Facilitate notification email filtering
* Generate notifications for important changes that github doesn't notify of
  * Code pushes
  * Label additions
* Ensure our repos are set up correctly (follow template, correct LICENSE, etc.)
* ~~Improved code-review tool, such as Reviewable~~
  * Batch review comments
  * Provide context in notification emails
  * Improve commit-by-commit review flow (comment preservation, etc.)
  * Allow comments on unchanged lines
  * Large PRs shouldn't display all changes in a single page

## Code organization

* [Use multiple repos](https://github.com/kubernetes/kubernetes/issues/24343)
  * **~~[Make the bot work on all repos](https://github.com/kubernetes/contrib/issues/1304)~~**
  * Investigate multi-repo management tools
    * [mixu](https://github.com/mixu/gr)
    * [murepo](https://github.com/fabioz/mu-repo)
    * [myrepos](https://github.com/joeyh/myrepos)
  * ~~**Move docs/{devel,proposals,design} out of the kubernetes repo** (to community, probably)~~
  * [Move cloudproviders out of the kubernetes repo](https://github.com/kubernetes/kubernetes/issues/2770)
  * [Move code in contrib to more specific repos](https://github.com/kubernetes/contrib/issues/762)
    * Find a home for project tools, such as mungegithub
* [Rationalize directory structure and trim dependencies](https://github.com/kubernetes/kubernetes/issues/4851)
* Out-of-process/binary/repo extensions (esp. admission control), which can run on stock Kubernetes releases

## Process and policy

* Need a policy/procedure for donated code (e.g., kubernetes-anywhere, kompose, kargo)
* ~~Need a policy about acceptable open-source licences for vendored dependencies (Apache 2 and [what else?](https://opensource.org/licenses))~~
* ~~Institute a multi-phase review process, including an opportunity for "shadow reviewers" to take a stab before the more experienced reviewer checks it over. Initial vetting, detailed review, final approval.~~
* ~~Mine git history to update pools of potential reviewers and add them to component-centric github teams~~
* Develop a sustainable process for issue management
* Develop a code "readability" / onboarding process, to ensure that contributors know our conventions and standards with respect to testing, docs, etc. Fix some number of project-health issues.
* Develop a "karma" system
* Define responsibilities for owners/maintainers: maintaining docs, fixing tests, user support, PR reviews, issue triage, etc.
* Identify reviewers/shepherds for features
* Establish contributor ladder progression
  * Firm up progression criteria
  * Decide linkage (or not) to github perms
* Clear criteria for removing maintainers
* Cleanup help-wanted labels, maybe subcategorize them, and ensure the issues are actionable by new contributors
* ~~Establish a convention for assigning issues to organization non-members (e.g., assigning to a bot)~~
* Institute design/API reviews
* Earn a [core infrastructure best practices badge](https://bestpractices.coreinfrastructure.org/)

## Documentation

* Overhaul developer docs (docs/devel)
  * [Guide for new contributors](https://github.com/kubernetes/kubernetes/issues/22923)
  * [Add onboarding docs](https://github.com/kubernetes/kubernetes/issues/23033)
  * [Style guide](https://github.com/kubernetes/kubernetes/issues/28322)
  * [Contributor workflow](https://github.com/kubernetes/kubernetes/issues/7335)
  * [Reorg developer guide steps](https://github.com/kubernetes/kubernetes/issues/13876)
  * [Document how to get someone's attention](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/kubernetes-wg-contribex/ZkbM2gm41SU/R8URQYZtBQAJ)
* Unify docs/proposals and docs/design
* [API documentation overhaul](https://github.com/kubernetes/kubernetes/issues/19680)
* [API examples](https://github.com/kubernetes/kubernetes/issues/17404)

## Debt cleanup

* Delete `revert-*` branches
* Delete gh-pages and doc placeholders in the kubernetes repo