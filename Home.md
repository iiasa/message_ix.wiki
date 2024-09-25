> [!CAUTION]
> This Wiki was archived on September 25, 2024. Before that, this page was last updated on August 26, 2020. 
> 
> The documentation for MESSAGEix can now be found at https://docs.messageix.org. Documentation for other projects is linked in their corresponding GitHub repositories and may be cross-linked from the MESSAGEix documentation.
> 
> For IIASA-internal users, additional information may be recorded in the [ECE Wiki](https://wiki.ece.iiasa.ac.at/wiki/index.php/Main_Page).

Welcome to the MESSAGEix wiki!

This also contains information relevant to the public [ixmp_source](https://github.com/iiasa/ixmp_source), [ixmp](https://github.com/iiasa/ixmp), and [message_doc](https://github.com/iiasa/message_doc) repositories; to keep information organized, the wikis on those repositories are disabled.

## Roadmap
Below are a variety of more enhancements or changes that have been proposed for the MESSAGEix ecosystem. Some of these are also discussed in existing [message_ix](https://github.com/iiasa/message_ix/issues), [ixmp](https://github.com/iiasa/ixmp/issues), and/or [ixmp_source](https://github.com/iiasa/ixmp_source/issues) issues.

- Develop and publish a release schedule/strategy (all).
- Add a `time` index to the `relation_activity` parameter (message_ix).

### Completed

- [[Reporting]] requirements, use-cases, and update plan.
- ~‘Decouple’ message_ix from ixmp_source:~ See [message_ix#254](https://github.com/iiasa/message_ix/issues/254).
  - ~Move MESSAGE-related code (such as the code that sets `map_tec_time`) from ixmp_source to message_ix (all).~
  - ~See [ixmp#182](https://github.com/iiasa/ixmp/pull/182).~
- ~Use Travis for Windows continuous integration testing. Currently we use AppVeyor. There have been periodic attempts to do this, e.g. [ixmp#184](https://github.com/iiasa/ixmp/pull/184)—however, we will wait until it seems easier than maintaining AppVeyor.~ Switched to using GitHub Actions for all platforms.


## See also
- [Contributing](https://message.iiasa.ac.at/en/latest/contributing.html) in the documentation itself for instructions on how to create PRs, development tips, code style, etc.
- [Energy Program internal wiki](https://github.com/iiasa/ene/wiki).