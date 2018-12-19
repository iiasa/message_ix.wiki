This page exists to collect use cases and architecture thoughts for the reporting infrastructure being developed in #142

## Use cases

## Architecture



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
pp = Reposting().load(...)
```