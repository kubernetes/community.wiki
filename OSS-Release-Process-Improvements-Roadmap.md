# Release Roadmap

## Automated testing health

### Open issues

- [ ] Add SIG labels to each of the e2e tests.
  - We had a fixit to do this, but many still don't have labels.  Who owns these tests?
  - Owner: ???
- [ ] Some test jobs are immediately failing before they start
  - [gce-etcd3](https://k8s-testgrid.appspot.com/release-master-blocking#gce-etcd3) has been failing to start since July 4th.  @mml said this job is really important
  - Owner: @jpbetz
- [ ] Many tests failing only on [GKE](https://k8s-testgrid.appspot.com/release-master-blocking#gke&sort-by-failures=) suites, but are passing on [GCE](https://k8s-testgrid.appspot.com/release-master-blocking#gce&sort-by-failures=) suites running the same set of tests.
  - Note from the [summary page](https://k8s-testgrid.appspot.com/release-master-blocking#Summary&sort-by-failures=), you can see that many of the GKE tests are broken whereas the gce tests almost all appear healthy
  - Owner: mbohlool@
- [ ] [Upgrade tests](https://k8s-testgrid.appspot.com/master-upgrade#gke-gci-1.7-gci-master-upgrade-cluster-new&sort-by-failures=) are failing when running the new test suite against a new cluster (upgraded)
  - The failing tests are new tests for 1.8.  Maybe the cluster is not being upgraded at all?
  - Who owns looking at the upgrade tests to keep them healthy? 
  - Owner: ??? (@mikedanese, @krousey, @roberthbailey)
- [ ] [Kubectl skew tests](https://k8s-testgrid.appspot.com/master-kubectl-skew#gce-1.7-master-cvm&sort-by-failures=) are flaky 
  - Owner: @pwittrock

