# The release life cycle

- Coding period
- Setup test infrastructure for new release
- Feature freeze soft (qualifying exceptions permitted at discretion of the release czar)
- Feature freeze hard (no exceptions permitted)
- Cut release branch
- Upgrade testing
- ???
- Profit

# Tasks and Responsibilities

## Before feature freeze (Given yourself a week)

In the week leading up to feature freeze you should begin preparing the required release infrastructure

### Setting up new release specific tests

Example PR [kubernetes/test-infra#127](https://github.com/kubernetes/test-infra/pull/127/files)

1. Test the script to create new projects on a fake project first
  - run `gcloud update` to make sure you have the most recent version of the tool
  - If the script breaks 1/2 through the project will be in a bad state and require manual work.  *Deleting the project will not allow you to recreate it.*  Test to make sure the script works before trying it on a real project.
1. Create the new GCE projects for use by the new jenkins jobs we will be creating
  - Reuse old projects for Scalability and AWS tests
  - Create new projects for all other tests
1. Create new jenkins jobs for the release test targets: Find these be search for the last release version on the jenkins page
  - Copy / update release jobs from last release
  - May need to add new release jobs that have been added since the last release

### Setting up new automated upgrade tests

## At time of freeze

### Update the merge bot to stop merging prs for later milestones

[Example PR](https://github.com/kubernetes/contrib/pull/1549/files)

## After feature freeze

### Authorizing 1-off exceptions to *soft* feature freeze

### Cutting the release branch

### Authorizing and overseeing cherry picks to the release branch

### Building release notes


