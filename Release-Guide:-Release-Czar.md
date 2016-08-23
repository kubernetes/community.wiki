# The release life cycle

- Coding period
...
- Start cutting alpha releases (sync with @david-mcmahon)
- Setup test infrastructure for new release
- Start cutting alpha releases (sync with @david-mcmahon)
- Feature freeze soft (qualifying exceptions permitted at discretion of the release czar)
- Start cutting beta releases (sync with @david-mcmahon)
- Feature freeze hard (no exceptions permitted)
- Cut release branch
- Upgrade testing
- ...
- Profit

# Tasks and Responsibilities

## Before feature freeze (Given yourself a week)

In the week leading up to feature freeze you should begin preparing the required release infrastructure

### Cut a daily alpha release

### Setting up new release specific tests

Example PR [kubernetes/test-infra#127](https://github.com/kubernetes/test-infra/pull/127/files)

1. Test the script to create new projects on a fake project first
  - run `gcloud update` to make sure you have the most recent version of the tool
  - If the script breaks 1/2 through the project will be in a bad state and require manual work.  *Deleting the project will not allow you to recreate it.*  Test to make sure the script works before trying it on a real project.
1. Create the new GCE projects for use by the new jenkins jobs we will be creating
  - Reuse old projects for Scalability and AWS tests
  - Create new projects for all other tests
1. Create new jenkins jobs for the release test targets: Find these be search for the last release version on the jenkins page
  - Start out using the `master` branch for testing (defined in `kubernetes-build.yaml`) and switch it when the release branch is cut
  - Copy / update release jobs from last release
  - Scalability and AWS tests shouldn't be updated until the branch is cut.  Leave a TODO for yourself and come back to this later
  - You may need to add new release jobs for test jobs have been added since the last release.  Ask around.

### Setting up new automated upgrade tests

## At time of freeze

### Start [Code Slush](https://github.com/kubernetes/community/wiki/Code-Slush)

- 

### Update the merge bot to stop merging prs for later milestones

- @lavalamp can help with this
- [Example PR](https://github.com/kubernetes/contrib/pull/1549/files)

## After feature freeze

### Authorizing 1-off exceptions to *soft* code freeze

### Cutting the release branch

### Authorizing and overseeing cherry picks to the release branch

### Building release notes


