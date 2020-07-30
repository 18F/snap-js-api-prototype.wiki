Right now, our prototype API supports only two states: Virginia and Illinois. 

There are two steps to adding a new state or territory:

1. Look up the state or territory's SNAP rules and add them to the [state_options.js](https://github.com/18F/snap-js-api-prototype/blob/main/src/program_data/state_options.js) file.
2. Add an integration test for the state in the [features folder](https://github.com/18F/snap-js-api-prototype/tree/main/features).

## Adding state options

All states and territories share a core set of federal SNAP eligibility rules. At the same time, "SNAP’s statutes, regulations, and waivers provide state agencies with various policy options that enable state agencies to adapt their programs to meet the unique needs of states" ([FNS](https://www.fns.usda.gov/snap/waivers/state-options-report]).

We express these differences as configuration in the project [state_options.js](https://github.com/18F/snap-js-api-prototype/blob/main/src/program_data/state_options.js) file. To add a new state or territory to the file:

1. Add the state key (examples: `"VA", "IL"`) to the outermost layer of the config option. 
2. Add the current year to the next level. This helps us pin each set of state configuration to a point in time.
3. Add information about Broad-Based Categorical Eligibility, income and asset limits.
4. Add information about state deduction options.

## Adding tests

TK