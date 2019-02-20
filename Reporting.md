This page exists to collect use cases and architecture thoughts for the reporting infrastructure being developed in [iiasa/message_ix#149](https://github.com/iiasa/message_ix/issue/149) and [iiasa/message_ix#142](https://github.com/iiasa/message_ix/pull/142). There is also a (non-public) Google Doc with further requirements and minutes of a meeting (on IIASA/ENE SharePoint).

## Requirements
These are sorted to the different components of in the software stack.

### …for the ix modeling platform
0. Provide equal support for any type of model that can be built on the ixmp.
   - i.e. not specific to GAMS.
0. Support the usage of **exogenous** data: data that is not produced or used by a model, but is needed to transform its outputs into reported quantities.
0. Support basic operations:
   a. Weighted sums using in- or out-of-model (exogenous) weights.
   b. Disaggregation using in- or out-of-model shares.
   c. Interpolation.
0. Support operations using quantities at different levels of aggregation, e.g. for ![eq1], some reporting operations should be able to use Axy whilst others use Axyz simultaneously.
0. Support configurable/custom operations.
0. Duplicate or clone existing operations for multiple sets of input or output quantities.
0. Support renaming of quantities using multiple name mappings:
   a. …given programmatically.
   b. …loaded from file.
0. Compute only a subset of quantities from a larger/complete reporting set.
   a. …for testing/development use-cases.
   b. …for high-performance use-cases.
   c. …using command-line arguments or other straightforward inputs to specify the subset.
0. Handle units for quantities intelligently.
   - Both quantities with provided units, and quantities with undefined units.
   - Derive units for operations such as division and multiplication.
0. Provide automated description of how quantities are computed, as text (console output) or image.
0. Callable through `retixmp`.

[eq1]: http://chart.apis.google.com/chart?cht=tx&chl=A_{xy}%20=%20\sum_{\forall%20z}{A_{xyz}}

### …for MESSAGEix framework
0. Provide equal support for any type of model that can be built in MESSAGEix, i.e. do not restrict based on specific features of any one model:
   - e.g. Clara's "hospital" model, i.e. where the 'node' set does not map to countries or geographical regions.
   - the Westeros and Austria tutorial models.
   - Single-country models, e.g. South Africa, Israel, others built using Behnam's tools.
   - Models with 'extra' features/detail added: MESSAGE-Access, MESSAGE-Transport.
   - MESSAGE global models.
0. Provide zero-config reporting, i.e. reporting that is automatically configured by introspection of the model structure. Including:
   - Calculate all outputs of commodities at all levels.
0. Support configurable/custom operations:
   a. …on exogenous sub-sets of model sets.
   b. …that exclude quantities from aggregation operations.
   c. …that compute the same quantity in different ways.
   d. Cumulative quantities with defined start and end periods.
0. Support configurable/custom reports.
   a. …defined programmatically.
   b. …loaded from a configuration file.
0. Perform (either automatically or per user input) operations related to model features including:
   a. …sub-annual time steps.
   b. …bi-directional commodity flows.
   c. …user-defined relations. (Probably not automatic; user will need to define reporting.)

### …for reporting in the MESSAGE global model
0. Support output/reporting towards different templates, e.g.
   - CD-LINKS
   - IAMC
0. Improve performance or provide an architecture that allows for future optimization.
   - Baseline: ~10 minutes on standard desktop hardware for the MESSAGE Global model. Longer for the basin-level model.
0. Perform operations related to model features including:
   a. …trade between regions.
0. Check consistency between the same quantities computed multiple ways.

### General

0. Provide output as objects that can be:
   a. …coerced into other formats.
   b. …written to common file formats including CSV and Excel.
0. Limit the number of required configuration files.
0. Balance the complexity/conciseness of configuration file format(s).
0. Limit [code duplication](https://en.wikipedia.org/wiki/Duplicate_code#Costs_and_benefits)
   - Re-use functionality provided by `pyam` where appropriate.

## Use cases
- Behnam develops a sub-annual version of the Austria tutorial, and wants to plot the results coming out of the resulting model.
- Paul develops a MESSAGEix-Transport version of the main global model, and wants to report aggregate results across different vehicle types and transport technology groups.
- Oliver uses the MESSAGE-GLOBIOM global model; and wants to define simple rules such as "every technology that takes coal commodity input from the primary level **and** outputs the electricity commodity at the secondary level" and have calculations performed for such groups.

## Architecture

**PNK**: At least three different ways of configuring reporting calculations have been suggested:
- Programmatic, as shown by DH at the 2018-12-19 development meeting & below.
- File-based, using YAML or other syntax, as below (as suggested by MG 2018-12-19).
- Introspective, by examining the sets and relations in the model/scenario definition (see e.g. Oliver's use case, above).

In the long run, these should be mix-and-match, e.g.
- Load a default YAML file, then programmatically add a few more calculations.
- Introspect many calculations, but then load some additional/replacement calculations defined in a file.

## API usage proposals

```
pp = Reporting()
  .add_activity(...)
  .add_activity()
  .aggregate(...)
  .build()
// reuse processing instance for multiple scenarios
pp.process(scenario1)
pp.process(scenario2)

// or
pp = Reporting().load(...)
```

Comment by @danielhuppmann: For any realistic use case even in a simple tutorial like Westeros, this will be a very long command. Also, the "write down all configs at once and then run it" is less intuitive from a new-user perspective compared to a "one step after the other" (first let's do primary energy, then do capacity, etc.)

Also, re-using the reporting for multiple scenarios within a notebook is an unlikely use case. In such a case, a user should place the specifications in config file so that it can be used across notebooks.


### Suggestion for using yaml as config as an extension of the current proposal

`specs.yaml`
```
- activity
    - Primary Energy|Wind
        - technology: wind_ppl
- aggregate
    - Primary Energy
```

Call reporting specs on scenario: `Reporting(scenario, 'specs.yaml')`

And/or add a function to the `message_ix.Scenario` class like `scenario.reporting('specs.yaml')`