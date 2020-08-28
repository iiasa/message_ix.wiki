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
  - "Maintainer" or "Owner" permissions for both projects on both sites; i.e. your account should appear in https://test.pypi.org/manage/project/ixmp/collaboration/.
- In the below:
  - `<version>` stands for the full version number, e.g. `1.2.0`.
    Always include all three parts: major, minor, and patch, i.e. `1.2.0` and never `1.2`.
    Look very carefully to see when `v<version>` versus `<version>` should be used.
  - `<upstream>` stands for your local name for the Git remote that is the IIASA Github repository.

## Before releasing

**Update these instructions.** Keep them current with actual practice.

**Handle deprecations.** You can find these by searching the code base for "deprecat".

A deprecation always involves *two* versions: (1) the version in which the item "is [marked as] deprecated", and (2) the version in which the item is removed. These must always be separated by at least one major version. For instance, an item marked as deprecated in v2.1 can be removed as of v3.0; an item marked as deprecated in v3.0 can be removed in v4.0, or later, e.g. in v5.0.

1. Mark new deprecations. Explicitly state the version when the removal is targeted, so that users can adjust their code.
2. Remove items targeted for this release.

   *Note:* This can be done at any point, and should be done before the release prep begins. For instance, a feature marked as deprecated in v2.0 *should* be removed before 3.0 is released. But *may* also be removed from the `master` branch *immediately after* 2.0.0 is released. This is preferred, because it forces tutorials, user code, etc. to stay ahead of deprecations.

## Releasing

1. Make a release candidate (RC) branch named e.g. `'release-<version>'`.
2. Update the following files:
   1. `setup.cfg` (message_ix only): Each version of message_ix depends on the corresponding version of ixmp.
      For instance, message_ix 3.1 depends on ixmp 3.1; not ixmp 3.0.
   2. `RELEASE_NOTES.rst`:
      - Rename the section `Next Release` to `v<version> (YYYY-MM-DD)`.
      - Add a short text description summarizing the release.
      - Optionally, add a section `Migration notes` explaining to users how to adjust to changes in the release.
   2. `README`:
      - Adjust the documentation badge to link to `stable` instead of `master` version.
   3. `tutorial/README.rst`:
      - Adjust the links to the tutorials, replacing all instances of `/blob/master/` with `blob/v<version>/`.
   4. `rixmp/DESCRIPTION` or `rmessageix/DESCRIPTION`:
      - Set the `Version: ` line.
3. Create a pull request to merge the RC branch into `'master'`.
   1. Ensure all continuous integration checks pass.
   2. On https://readthedocs.com, enable the build of the RC branch and ensure the docs build correctly.
4. Test publishing using TestPyPI.
   1. On your local machine, create a *temporary* tag for the release number: `git tag v<version>`
      - This is **NOT** the commit we will distribute. The tag is only for testing.
      - **DO NOT** push this tag to `<upstream>`!
   2. Build and check:
      ```
      rm -rf build dist
      python3 setup.py bdist_wheel sdist
      twine check dist/*
      ```
      This should complete without any errors.
      If it does not: fix any issues, create new commit(s), retag (`git tag -d v<version>` then `git tag <version>`), and try again.
   3. Publish and check:
      ```
      twine upload -r testpypi dist/*
      ```
      View and download the package from TestPyPI to ensure the README and contents are complete and free of errors.
   4. Delete the test tag: `git tag --delete v<version>`
5. On Github, merge the RC PR using the ‘rebase’ approach.
6. On your local machine, pull the now-updated `master`, tag and push:
   ```
   git checkout master
   git pull <upstream> master
   git tag v<version>
   git push <upstream> --tags
   ```
7. On [Read The Docs](https://readthedocs.com), set the privacy level for the docs built from the new `v<version>` tag to “Public.”
8. Publish on PyPI:
   ```
   rm -rf build dist
   python3 setup.py bdist_wheel sdist
   twine check dist/*
   twine upload dist/*
   ```
9. Create a new release on GitHub.
   - Choose the existing tag `v<version>` created/pushed earlier; do *not* create a new one.
   - Add a link to the section in the “What's New” page of the documentation corresponding to the new release.
10. (If a new major version) Create a new maintenance branch named `<major>.x`, e.g. `2.x`, starting from the tagged commit.
11. Update on conda-forge.
    A PR should automatically be opened by a bot after the GitHub release (sometimes this takes up to 30 minutes).
    1. Confirm that any new dependencies are added. The minimum versions in `meta.yaml` should match the versions in `setup.cfg`.
    2. Ensure that tests pass and complete any other checklist items.
    3. Merge the PR.
    4. Check that the new package version appears on conda-forge. This may take up to several hours.
12. Announce the release(s) on our mailing list/Google group and/or on Twitter. Copy the text from the What's New page of the built documentation.

## After the release

**Update the following files.** Make a single commit directly to `master` with a message like “Reset to development state”. The following changes essentially reverse the changes under step (2) in the release procedure, above.
- `RELEASE_NOTES.rst`: Add new section `Next Release` and subsection `All changes` above the section for the release.
- `README`: Adjust the docs badge to link to `master` instead of `stable`.
- `tutorial/README.rst`: Replace all instances of `/blob/v<version>/` with `blob/master/`.
- `rixmp/DESCRIPTION` or `rmessageix/DESCRIPTION`: Append `.9000` to the `Version: ` line, e.g. `2.0.0.9000`, which indicates a development version following v2.0.0.