# 1.5 Milestones

## Roles assigned
#### Owner: 1.4 Release czar
- [ ] 1.5 release czar assigned - *master_open + 3w*
- [ ] Supporting staff (3) defined - *master_open + 3w*
  - [ ] [Whip](https://en.wikipedia.org/wiki/Whip_(politics))
  - [ ] Upgrade + Testing lt.
  - [ ] Cherrypick lt.

## Release branch tests
#### Owner (New tests): New feature owner 
#### Owner (Existing tests): 1.5 Upgrade + Test lt.
- [ ] **1.5 feature e2e test jobs added to the release branch test page**: *feature_freeze_date*
- [ ] 1.4 and older e2e test jobs added to the release branch test page: *master_open + 3w*
- [ ] 1.2 -> 1.5 upgrade test jobs added to the release branch test page: *master_open + 3w*
- [ ] 1.3 -> 1.5 upgrade test jobs added to the release branch test page: *master_open + 3w*
- [ ] 1.4 -> 1.5 upgrade test jobs added to the release branch test page: *master_open + 3w*

## Checking in code
#### Owners: Code author and reviewer
#### MetaOwner: Whip
- [ ] Feature development: *ffd*
- [ ] Non-regression bug fixes: *release_date - 2w*
- [ ] Regression bug fixes (non-blocking): *release_date - 1w* 
- [ ] Regression bug fixes (blocking): *release_date - 1d*
- [ ] Test fixes: *release_date - 3d*

## Upgrade testing
#### Owner: Owner of resource under test
#### MetaOwner: Upgrade + Test lt.
- [ ] Manual upgrade testing for resources without automated upgrade testing: *feature_freeze_date + 1w*

## 1.5 Feature Issues moved out of the Milestone
#### Owners: Issue creator + assignee
#### MetaOwner: Whip
- [ ] All non-bug issues moved out of the 1.5 milestone: *feature_freeze_date*
 - Update a bot to ping these
 - Move these to 1.6
- [ ] All p2 issues moved out of the 1.5 milestone: *release_date - 3w*
 - Move these to 1.6

## P0 Flake Resolution
#### Owners: Flake assignee + TL / Sig lead
#### MetaOwner: Whip
- [ ] Triage P0 flake for possible reassignment: *creation_time + 3d*
- [ ] Root cause P0 flake: *creation_time + 1w*
- [ ] Resolve P0 flake: *creation_time + 1.5w*
