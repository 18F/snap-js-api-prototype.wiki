## Reviewing feature tests

To audit or review the SNAP eligibility rules expressed in this API, start with the files in the `features` folder. This folder contains feature tests (other similar terms include end-to-end tests or integration tests). The feature tests take different combinations of high-level inputs to the API and test them against expected outputs. We currently have feature tests for VA and IL SNAP: 

+ [Virginia](https://github.com/18F/snap-js-api-prototype/blob/main/features/va.feature)
+ [Illinois](https://github.com/18F/snap-js-api-prototype/blob/main/features/il.feature)

The feature tests start by defining a set of defaults under the "Background", which can be overriden for each test. 

These tests are written in [Gherkin](https://en.wikipedia.org/wiki/Cucumber_(software)#Gherkin_language), a language meant to be human-readable, and to bridge the gap between business/policy oriented people and people writing code. 

## Questions, suggestions, or proposed changes

If you have questions or comments about one of the rules defined in these feature tests, but don't have the technical background to interact directly with the code, feel free to reach out over [email](eligibility-apis-initiative@gsa.gov). 

If you would like to add a feature test, or propose a change to an existing feature test, feel free to [open a pull request](https://github.com/18F/snap-js-api-prototype/compare).

## Reading the logic

Even if you don't consider yourself a programmer or know how to code, you may be interested in looking at the logic behind the SNAP eligibility rules in this API. The three SNAP eligibility tests (gross income test, net income test, and asset test) would be a good place to start. You can find those files here:

+ [Gross income test (Javascript)](https://github.com/18F/snap-js-api-prototype/blob/main/src/tests/gross_income_test.js)
+ [Net income test (Javascript)](https://github.com/18F/snap-js-api-prototype/blob/main/src/tests/net_income_test.js)
+ [Asset test (Javascript)](https://github.com/18F/snap-js-api-prototype/blob/main/src/tests/asset_test.js)

You might also be interested in how we calculate net and gross income:

+ [Gross income (Javascript)](https://github.com/18F/snap-js-api-prototype/blob/main/src/income/gross_income.js) 
+ [Net income (Javascript)](https://github.com/18F/snap-js-api-prototype/blob/main/src/income/net_income.js)