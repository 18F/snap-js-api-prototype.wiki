As a greenfield project, this API has not gone through an annual update of SNAP eligibility limits, allotments, and standard deductions.

First, we will need to unblock annual updates by adding `targetYear` as an API input and un-hardcoding 2020 from the [program_data_api](https://github.com/18F/snap-js-api-prototype/tree/main/src/program_data_api) classes that fetch SNAP program limits and data: https://github.com/18F/snap-js-api-prototype/issues/30.

Once that path is unblocked, when new SNAP limits, allotments, and standard deductions are published for a given year, all files under [program_data](https://github.com/18F/snap-js-api-prototype/tree/main/src/program_data) should be updated:

+ [ ] max_allotments.js
+ [ ] max_shelter_deductions.js
+ [ ] min_allotments.js
+ [ ] net_monthly_income_limits.js
+ [ ] standard_deductions.js
+ [ ] state_options.js

Once the updates have been added and reviewed, the project could distribute a new `api.js` file to users with SNAP calculator sites. Clients using the API would increment their `targetYear` when ready. 