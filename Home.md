Welcome to the fabric8-test wiki!
# E2E tests for the OSIO boosters

## Current Build Status

### E2E tests

| | Cluster | Beta | Released |
| :-------------: | :-------------: | :-------------: | :-------------: |
| SMOKE |  1a <hr/> 1b<hr/> 2<hr/> 2a<hr/>Prod-preview(2a)| [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-smoketest-us-east-1a-beta)](https://ci.centos.org/job/devtools-test-e2e-openshift.io-smoketest-us-east-1a-beta/) <hr/>NIL  <hr/> NIL <hr/>NIL <hr/>[![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-prod-preview.openshift.io-smoketest-pr-us-east-2a-beta/)](https://ci.centos.org/job/devtools-test-e2e-prod-preview.openshift.io-smoketest-pr-us-east-2a-beta/)| [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-smoketest-us-east-1a-released/)](https://ci.centos.org/job/devtools-test-e2e-openshift.io-smoketest-us-east-1a-released/)  <hr/>[![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-smoketest-us-east-1b-released/)](https://ci.centos.org/job/devtools-test-e2e-openshift.io-smoketest-us-east-1b-released/) <hr/>[![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-smoketest-us-east-2-released/)](https://ci.centos.org/job/devtools-test-e2e-openshift.io-smoketest-us-east-2-released/) <hr/>[![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-smoketest-us-east-2a-released/)](https://ci.centos.org/job/devtools-test-e2e-openshift.io-smoketest-us-east-2a-released/) <hr/>[![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-prod-preview.openshift.io-smoketest-pr-us-east-2a-released/)](https://ci.centos.org/job/devtools-test-e2e-prod-preview.openshift.io-smoketest-pr-us-east-2a-released/) | | - |
| Login |  1a <hr/> 1b<hr/> 2<hr/> 2a | NIL <hr/>NIL <hr/>NIL <hr/>NIL |[![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-logintest-us-east-1a-released)](https://ci.centos.org/view/Devtools/search/?q=devtools-test-e2e-openshift.io-logintest-us-east-1a-released) <hr/> [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-logintest-us-east-1b-released/)](https://ci.centos.org/view/Devtools/search/?q=devtools-test-e2e-openshift.io-logintest-us-east-1b-released/) <hr/> [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-logintest-us-east-2-released)](https://ci.centos.org/view/Devtools/search/?q=devtools-test-e2e-openshift.io-logintest-us-east-2-released) <hr/> [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-logintest-us-east-2a-released/)](https://ci.centos.org/job/devtools-test-e2e-openshift.io-logintest-us-east-2a-released/) | - || - || - |
| che | 1b <hr/> Prod-preview(2a) | [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-openshift.io-che-us-east-1b-released)](https://ci.centos.org/view/Devtools/search/?q=devtools-test-e2e-openshift.io-che-us-east-1b-released/) <hr/> [![Build Status](https://ci.centos.org/buildStatus/icon?job=devtools-test-e2e-prod-preview.openshift.io-che-pr-us-east-2a-released)](https://ci.centos.org/view/Devtools/search/?q=devtools-test-e2e-prod-preview.openshift.io-che-pr-us-east-2a-released/) | NIL <hr/> NIL| - | - |

## Overview

These tests are intended to provide automated end-to-end (E2E) tests for production and stage environment of OpenShift.io.

The default test suite is called smoketest which serves as a monitoring of the product. It is expected to run relatively fast therefore this suite will NOT test multiple boosters, multiple pipeline types, advanced interactions with Che etc., this should be done by unit, functional or integration tests of particular components.

DANGER-ZONE: Running these tests will reset your OpenShift.io user environment if `OSIO_DANGER_ZONE` environmental variable is set to `true`. This will result in your spaces, projects, etc. being deleted in OpenShift.io - To avoid resetting your user environment, make sure the `OSIO_DANGER_ZONE` environmental variable is not set to `true` (default is `false`, see the configuration). The test scenario files are contained in the "test-scenario" directory.

## End to end test on OSiO

See: https://github.com/fabric8io/fabric8-test/blob/master/ee_tests/README.md
