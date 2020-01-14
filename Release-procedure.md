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

## Releasing

1. Make a release candidate branch named e.g. `'release-<version>'`.
2. Make the following updates:
   1. Deprecate any portion of the API that was marked for deprecaton in the last release.
      You can find them by searching the code base for "deprecate".
   2. `RELEASE_NOTES.md`:
      - Rename the section `# Next Release` to e.g. `# v<version>`.
      - Optionally, add a short text description summarizing the release.
        If you do this, also add a sub-header `## All changes` above the list of individual PRs.
   3. `tutorial/README.rst` (both packages):
      - Adjust the links to the tutorials, replacing all instances of `/blob/master/` with `blob/v<version>/`.
   4. `rixmp/DESCRIPTION` (ixmp only):
      - Set the `Version: ` line.
   5. `message_ix/model/version.gms` (message_ix only):
      - Set the VERSION_MAJOR, VERSION_MINOR, and VERSION_PATH variables.
        (These are read by `setup.py` to determine the version.
        ixmp instead uses Versioneer to set the version based on the git tag).
3. Create a pull request to merge the RC branch into `'master'`.
   1. Wait for tests and checks to pass.
   2. On https://readthedocs.com, enable the build of the RC branch and ensure the docs are built correctly.
4. On your local machine, create a *temporary* tag for the release number: `git tag v<version>`
   - This is **NOT** the commit we will distribute. The tag is only for testing.
   - **DO NOT** push this tag to `<upstream>`!
5. Test publishing to PyPI:
   ```
   rm -rf build dist
   python3 setup.py bdist_wheel --universal
   twine upload --repository-url https://test.pypi.org/legacy/ dist/*
   ```
   This should complete without any errors.
   If it does not: fix any issues, create new commit(s), retag (`git tag -d v<version>` then `git tag <version>`), and try again.
6. On your local machine, delete the testing tag: `git tag -d v<version>`
7. On Github, merge the RC PR into `'master'`.
8. On your local machine, switch to the now updated master branch:
   ```
   git checkout master
   git pull <upstream> master
   ```
9. Tag the release number: `git tag v<version>`
   - For ixmp, `versioneer` automatically updates the version number based on the tag.
   - This is now the official tagged commit.
10. Push the tag upstream: `git push <upstream> --tags`
11. Publish to PyPI:
    ```
    rm -rf build dist
    python3 setup.py bdist_wheel --universal
    twine upload dist/*
    ```
12. Make a new release on Github
    - Make sure that you choose the same tag name as was used earlier.
    - Copy the text from `RELEASE_NOTES` into the release description box, and/or link to the section in the “What's New” page of the documentation corresponding to the new release.
13. Update on conda-forge.
    A PR should automatically be opened by the bot after the Github release.
    1. Confirm that any new dependencies are added there, and that the tests pass.
    2. Merge the PR.
14. Update the version pointers on Read The Docs:
    - `stable` should point to the release you have just made.
    - `latest` should point to `master`.
15. Announce it on our mailing list/Google group.
    - Again, just copy the now rendered HTML from the Github release directly in the email.

## After the release

1. Edit `RELEASE_NOTES.md` and add a new header `# Next Release` above the section just released.
2. (ixmp only) Edit `rixmp/DESCRIPTION` and set the version to `<version>.9000`, indicating a development version.