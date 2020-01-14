## Preliminaries

- The procedure applies to both ixmp and message_ix.
- The ixmp release must be processed _before_ message_ix.
- The person (or persons) processing the release need the following authorizations:
  - Maintainer or Owner on both Github repositories.
  - Maintainer on the
    [conda-forge/ixmp-feedstock](https://github.com/conda-forge/ixmp-feedstock)
    and
    [conda-forge/message-ix-feedstock](https://github.com/conda-forge/message-ix-feedstock)
    repositories.
    This means your Github account is listed in the file `recipe/meta.yaml`, under the key `recipe-maintainers:`.
  - Accounts on both https://test.pypi.org and https://pypi.org.
- In the below:
  - `<version>` stands for the full version number, e.g. `1.2.0`.
    Always include all three parts: major, minor, and patch, i.e. `1.2.0` and never `1.2`.
  - `<upstream>` stands for your local name for the remote that is the IIASA Github repository.

## Before releasing

1. Deprecate any portion of the API that was marked for deprecation in the last release.
   You can find these by searching the code base for "deprecate".

   Note: This can be done at any point. For instance, a feature marked as deprecated in version 2.0.0 *must* be removed before 3.0.0 is release. But *may* also be removed from the `master` branch *immediately after* 2.0.0 is released. This is preferred, because it forces tutorials, user code, etc. to stay ahead of deprecations.
2. If the major or minor version of message_ix has changed, then the ixmp_source file src/main/java/at/ac/iiasa/ixmp/modelspecs/MESSAGEspecs.java must be updated, and a corresponding new ixmp release is *required*. For example, see [ixmp_source#256](https://github.com/iiasa/ixmp_source/pull/256).

   Note: we plan to remove this linkage and requirement as soon as possible. See [message_ix#254](https://github.com/iiasa/message_ix/issues/254).

## Releasing

1. Make a release candidate (RC) branch named e.g. `'release-<version>'`.
2. Update the following files:
   1. `RELEASE_NOTES.rst`:
      - Rename the section `Next Release` to `v<version>`.
      - Optionally, add a short text description summarizing the release.
        If you do this, also add a sub-header `All changes` above the list of individual PRs.
   2. `tutorial/README.rst` (both packages):
      - Adjust the links to the tutorials, replacing all instances of `/blob/master/` with `blob/v<version>/`.
   3. `rixmp/DESCRIPTION` (ixmp only):
      - Set the `Version: ` line.
   4. `message_ix/model/version.gms` (message_ix only):
      - Set the VERSION_MAJOR, VERSION_MINOR, and VERSION_PATH variables.
        (These are read by `setup.py` to determine the version.
         imxp uses a different mechanism: `versioneer` automatically updates the version number based on the tag.).
3. Create a pull request to merge the RC branch into `'master'`.
   1. Ensure all continuous integration checks pass.
   2. On https://readthedocs.com, enable the build of the RC branch and ensure the docs build correctly.
4. Test publishing to PyPI.
   1. On your local machine, create a *temporary* tag for the release number: `git tag v<version>`
      - This is **NOT** the commit we will distribute. The tag is only for testing.
      - **DO NOT** push this tag to `<upstream>`!
   2. Build and publish:
      ```
      rm -rf build dist
      python3 setup.py bdist_wheel --universal
      twine upload --repository-url https://test.pypi.org/legacy/ dist/*
      ```
      This should complete without any errors.
      If it does not: fix any issues, create new commit(s), retag (`git tag -d v<version>` then `git tag <version>`), and try again.
   3. Delete the test tag: `git tag -d v<version>`
5. On Github, merge the RC PR into `master`.
6. On your local machine, pull the now-updated `master`, tag and push:
   ```
   git checkout master
   git pull <upstream> master
   git tag v<version>
   git push <upstream> --tags
   ```
7. Publish on PyPI:
   ```
   rm -rf build dist
   python3 setup.py bdist_wheel --universal
   twine upload dist/*
   ```
8. Create a new release on GitHub.
    - Choose the existing tag `v<version>` created/pushed earlier; do *not* create a new one.
    - Add a link to the section in the “What's New” page of the documentation corresponding to the new release.
    - If a new major version: also create a new maintenance branch named `<major>.x`, e.g. `2.x`, starting from the tagged commit.
9. Update on conda-forge.
   A PR should automatically be opened by a bot after the GitHub release (sometimes this takes up to 30 minutes).
   1. Confirm that any new dependencies are added there, that the tests pass, and complete any other checklist items.
   2. Merge the PR.
   3. Check that the new package version appears on conda-forge.
10. On Read The Docs, update the version pointer for `stable` to point to the latest maintenance branch (e.g. `2.x`) if you created a new one in step 8.
    (RTD's `latest` should always point to the `master` branch.)
11. Announce the release(s) on our mailing list/Google group. Copy the text from the What's New page of the built documentation.

## After the release

1. Update the following files. Make a single commit directly to `master` with the message “Reset to development state”.
   1. `RELEASE_NOTES.rst`: Add new section `Next Release` above the section just released.
   2. `tutorial/README.rst` (both packages): Replace all instances of `/blob/v<version>/` with `blob/master/`.
   3. `rixmp/DESCRIPTION` (ixmp only): Append `.9000` to the `Version: ` line, e.g. `2.0.0.9000`, which indicates a development version.