# Work In Progress

***

The purpose of this guide is to walk developers through the process of contributing code to kubectl.

If you are new to contributing code to Kubernetes, kubectl is a great place to start because it is relatively easy to quickly test your changes and iterate against (e.g. it doesn't require setting up and tearing down a whole cluster to push your change)!

# So you want to contribute your first change to kubectl?

1. Find an issue of reasonable scope and complexity for new contributors that is of interest to you
  - [Search query for new contributor kubectl issues](https://github.com/kubernetes/kubernetes/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Agood-for-contributor-onboarding%20label%3Acomponent%2Fkubectl%20-label%3Acontributor-onboarding-assigned)
  - *Pick an issue that does not have an assignee*
2. Once you have found an issues that you want to commit to completing, leave a comment on the issue stating that you would like to claim it. e.g. `@pwittrock #dibs on this issue`.  A repo maintainer will mark the issue with a label indicating it is no longer available `contributor-onboarding-assigned`.
  - *We use a label for assignment because issues can only be assigned to members of the organization and not all contributors are organization members.*
3. Shadow at least 2 PR reviews: Code reviews are a huge part of Kubernetes development, and it is important that you have familiarized yourself with the process before committing code
  - Find an open [label:component/kubectl PR](https://github.com/kubernetes/kubernetes/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20label%3Acomponent%2Fkubectl)
  - Leave a comment on the PR that you are shadowing the review e.g. `I would like to shadow this code review`
  - Read the code, understand what it does, leave comments and ask questions about potential issues.
4. Sending your PR for review
  - Once you have shadowed a couple PRs and completed your resolution of the issue send a merge request from your fork to the main repo.
  - **Make sure you have added automated tests for your changes**
  - **Make sure you have updated the kubectl cmd text if it should be updated**
  - At-mention either @AdoHe or @pwittrock in a comment to get past email filters e.g. `@pwittrock Ready for review`
  - Expect some sort of response within 2-3 business days.  If you do not get one in that time see the [How to get help](#how-to-get-help) section for reaching out more directly
  - Add to the PR description `fixes #<original issue number>`

# Becoming a kubectl maintainer
*TODO: Write this*

# Expectations around ownership and maintenance of code you contribute
*TODO: Write this*
- For issues marked with `good-for-contributor-onboarding` - no further commitment post merge required
- For significant feature additions - TBD

# Guidelines
*TODO: Write this*

# How to get help
1. For questions specific to the issue: At-mention @AdoHe or @pwittrock on the issue
  - e.g. `@AdoHe I am a little bit confused about what is meant by...`
1. For general developer questions: Use the #kubernetes-dev slack channel
  - sign up for a free account at: http://slack.kubernetes.io
  - Go to the #kubernetes-dev channel and ask for help. e.g. `I am getting this error when I try to run make...`
  - If you are not able to get help generally from the dev channel - at-mention @adohe or @pwittrock in the dev channel