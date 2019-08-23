This page lists a variety of more major enhancements that have been proposed for the MESSAGEix ecosystem. Some of these are also discussed in existing [message_ix](https://github.com/iiasa/message_ix/issues), [ixmp](https://github.com/iiasa/ixmp/issues), and/or [ixmp_source](https://github.com/iiasa/ixmp_source/issues) issues.

- Develop and publish a release schedule/strategy (all).
- Add a `time` index to the `relation_activity` parameter (message_ix).
- ‘Decouple’ message_ix from ixmp_source:
  - Move MESSAGE-related code (such as the code that sets `map_tec_time`) from ixmp_source to message_ix (all).
  - See [ixmp#182](https://github.com/iiasa/ixmp/pull/182).
- Use Travis for Windows continuous integration testing. Currently we use AppVeyor. There have been periodic attempts to do this, e.g. [ixmp#184](https://github.com/iiasa/ixmp/pull/184)—however, we will wait until it seems easier than maintaining AppVeyor.