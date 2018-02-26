Unit Tests: [![Build Status](https://travis-ci.org/MockCode/MockCode.svg?branch=master)](https://travis-ci.org/MockCode/MockCode)
 iOS: [![Build status](https://build.appcenter.ms/v0.1/apps/b8b57cb3-e3f7-4a43-ba80-f77012d4962f/branches/master/badge)](https://appcenter.ms)
  Android: [![Build status](https://build.appcenter.ms/v0.1/apps/d9bb5824-e4c7-4c33-aff2-be38fc4c9ea8/branches/master/badge)](https://appcenter.ms)

## Methodology

Our device Testing is broken into three categories: JS unit testing provided through JEST, UI testing provided though MS APP center, and on device testing provided though Apple's TestFlight

Every push will be run through a suite of testing to ensure that the project builds and working as expected.

Badges can keep track of each platform and report if things are passing.


## JEST
Jest is a unit testing provider that will work for the pure js functions in out project. On every push Travis CI will pull our project and run these tests. This allows for a quick view of what is working on the project and if a commit breaks something.

For react-native projects the most important unit test is if the app renders. This functionality ensures there are no undefined variables variables and the app can fully render and there will be no issues when running the code.



## App Center
App center provides a build platform for device binaries. On push, versions will be built for each platform and on device testing is run. Screenshots are taken to ensure that each page is reachable and functioning properly.  

## TestFlight
Major stable versions will be deployed to TestFlight which provides the ability to install the app from the Apple's beta app store. This version is updated less frequently and is a stable 