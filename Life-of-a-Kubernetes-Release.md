# Intro

Below is a description of all the tasks required to release a new minor version of Kubernetes.  The goal here is that with these roles defined, basically anyone involved in the project could take over a role and we’d have a successful release.

## Roles

- Release Scheduler (historically [goltermann](https://github.com/goltermann))
- Release Czar (historically [several people](https://github.com/kubernetes/community/wiki))
- Contributor (anyone working on code for Kubernetes)

# Phases of a Kubernetes Release

The below is a chronological listing of the phases of a Kubernetes release.

## Scheduling (~1 month before milestone start)

Release Scheduler
- generate the minor release schedule (coding, stabilization, release date)
  - use previous milestones as guideline
  - take holiday times into account
- circulate schedule draft to kubernetes-dev
- discuss in community meeting and gain agreement from the community on the proposed dates
- submit PR to post schedule in https://github.com/kubernetes/features/release-1.x

## Planning (first week of milestone)

Release Czar
- drive getting features into [features](https://github.com/kubernetes/features/issues) repo
- ensure all features for this milestone are tagged with the v1.x milestone

## Coding (many weeks of core development)

Contributors will be submitting code for features and bugs. Next work will come as the feature complete date approaches.

Release Czar
- produce scheduled Alpha releases every 2 weeks using the guided end-to-end release procedure [20-45 minutes]
- maintain publicly accessible calendar with state of releases [1m/week]

## Feature Complete (last week of Coding phase)

Release Scheduler
- send out reminder email kubernetes-dev@googlegroups.com with a week to go
  - remind of feature compelte date and overall milestone schedule
  - remind of [exception process](https://github.com/kubernetes/features/blob/master/EXCEPTIONS.md) for feature complete date

Release Czar
- watch features repo and make the call on punting features that don’t hit the feature complete date
- prep labels in features repo "alpha-in-1.x, beta-in-1.x, stable-in-1.x" and work to get applied to each issue
- once feature complete is hit, enable Merge Queue [slush](https://github.com/kubernetes/community/wiki/Code-Slush)
  - make a PR against contrib setting the --do-not-merge-milestone flag of the submit queue
  - restart the queue
  - this should be undone when incoming PRs for the milestone have slowed enough that no more roll-up cherrypicks will be done
  - this ensures that we don't accidentally pick up anything that will make rebases hard

## Burndown Period (the last 4 weeks of milestone)

Release Scheduler
- start 2-3x per week meetings, inviting kubernetes-milestone-burndown@googlegroups.com
- clarify meaning of priority within the milestone
  - P0 means “cannot ship Beta without a fix”
  - P1 means “cannot ship Final without a fix”
  - P2 and P3 mean “will take if done in time”
  - not in milestone means “will not be merged by queue”
- run meetings, and prep with [queries](https://gist.github.com/goltermann/1ffd9a402c3bebeba048be487c4c76cb) for:
  - submit queue status
  - issues remaining
    - all issues in milestone
    - P0 and P1 non-doc issues
  - PRs in flight
  - feature issues in milestone
  - open test flake issues

Release Czar
- Kube-up a cluster with the hopefully-last beta build and check the API to ensure that expected new APIs are present and new APIs are not present.  Compare to previous minor release.  Disable APIs for features that are not going to get finished, and tell owner to enable for features that are supposed to be done.

### Branch cut

We need to cut the branch at some point to set up new test jobs against it. This should happen after feature complete and after the merge queue is in slush. It's typically put in the schedule by the Release Scheduler, but ends up being dictated by build stability and test results, not date-driven.

Release Czar
- use the Anago tool to branch (create a full build with with tagging, deployments and notifications)
  - executing [Anago with a single input](https://github.com/kubernetes/release#instructions-quick-start) - the new branch name.  The process does a complete build for a new alpha and new beta, publishes all of the artifacts and notifies the team and community [45 minutes]

Once the branch is cut, we exit code slush and anything may merge into master (which is now tracking the next minor milestone).

### Cherry-pick management (post branch cut)

[Phases](https://github.com/kubernetes/kubernetes/blob/master/docs/devel/cherry-picks.md#how-do-cherrypick-candidates-make-it-to-the-release-branch):

Release Czar

1. use a [branch fast forward](https://github.com/kubernetes/release/blob/master/branchff) procedure/tool to resync (“roll-up”) the branch to master on-demand as we stabilize master - for the current milestone. [2 minutes]
1. switch to batched cherrypicks - the release czar approves all cherrypicks

In this stage, the Release Czar needs to be increasingly strict about what goes in - the default is "no". Just because it is a bug doesn't mean it goes in. Weigh the severity of bug with amount of changes for the bug, riskiness of the change. Things like data corruption may meet the bar, while things like regressions in CLI output may not.

Cherry pick procedure: [eparis](https://github.com/eparis) has managed this in the past. [cherrypick.k8s.io](http://cherrypick.k8s.io/#/queue) is the cherrypick queue.

### Continuous Testing

Continuous integration testing is provided by Jenkins, specifically Critical Builds.

A synced set of tests at HEAD takes a minimum of 4 hours 40 minutes if the landing of the last commit coincides perfectly with job scheduling.
- the basic build job feeds the other jobs [~40 minutes] PLUS
- the longest running Jenkins job [~4 hours]

Due to job scheduling delays, flakes and other testing (infrastructure) failures, getting a strictly clean binary signal from the continuous integration testing for a specific commit can take days.

Release Czar
- stay on top of testing and make a call to fast track a release (skip testing) if necessary [ongoing]

### Upgrade Testing

When the release candidate is cut we need to make sure that it’s possible to upgrade previous stable version to the candidate and then roll back to the stable version. Currently this process is manual and the biggest part of it is making sure that our upgrade scripts work. 
- script from version X+1 has to be able to upgrade version X to X+1 (both master and nodes)
- script from version X has to be able to downgrade version X+1 to X (both master and nodes)

During each test we need to check if each feature available in version X keeps working after upgrade and downgrade. We also need to make sure that each feature available in X+1 doesn’t cause state corruption after downgrade to version X.

Phases of upgrade tests:
- start cluster in version X and verify it
- upgrade master to version X+1 and verify the cluster
- upgrade all Nodes to version X+1 and verify the cluster
- downgrade all Nodes to version X and verify the cluster
- downgrade master to version X and verify the cluster

The 1.3 iteration of upgrade tests took roughly 3 days of work for 5 engineers - mostly because upgrade scripts were very broken and had to be fixed. This process needs to be automated.

## Ongoing patch releases (post 1.x.0 launch)

Release Czar
- manages incoming patches using github labels [ongoing]
- works with GKE team to move bug fixes and needed patches [ongoing]
- initiates a patch release using the [Anago Release Tool](https://github.com/kubernetes/release/blob/master/anago)
