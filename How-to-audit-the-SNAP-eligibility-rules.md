To audit or review the SNAP eligibility rules expressed in this API, start with the files in the `features` folder. This folder contains feature tests, which take different combinations of high-level inputs to the API and test them against expected outputs. We currently have feature tests for VA and IL SNAP: 

+ [Virginia](https://github.com/18F/snap-js-api-prototype/blob/main/features/va.feature)
+ [Illinois](https://github.com/18F/snap-js-api-prototype/blob/main/features/il.feature)

The feature tests start by defining a set of defaults under the "Background", which can be overriden for each test. 

These tests are written in [Gherkin](https://en.wikipedia.org/wiki/Cucumber_(software)#Gherkin_language), a language that is meant to be human-readable to bridge the gap between business/policy oriented people and people writing code. 

If you have questions or comments about one of the rules defined in these feature tests, but don't have the technical background to interact directly with the code, feel free to reach out over [email](eligibility-apis-initiative@gsa.gov). 

If you would like to add a feature test, or propose a change to an existing feature test, feel free to [open a pull request](https://github.com/18F/snap-js-api-prototype/compare).