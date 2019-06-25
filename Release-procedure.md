# Preliminaries

- The procedure applies to both ixmp and message_ix.
- The ixmp release must be processed _before_ message_ix.
- The person (or persons) processing the release need the following authorizations:
  - Maintainer or Owner on both Github repositories.
  - Maintainer on the conda-forge/ixmp-feedstock and conda-forge/message-ix-feedstock repositories.
  - Accounts on both test.pypi.org and test.pypi.org.

# Steps

1. Make a release candidate branch named e.g. `'release-1.2.0'`.
2. Make the following updates:
   a. Deprecate any portion of the API that was marked for deprecaton in the last release.
      You can find them by searching the code base for "deprecate".
   b. Update `RELEASE_NOTES.md`:
      - Rename the section `# Next Release` to e.g. `# v1.2.0`.
      - Optionally, add a short text description summarizing the release.
        If you do this, also add a sub-header `## All changes` above the list of individual PRs.
3. Create a pull request to merge the RC branch into `'master'`.
   Wait for tests and checks to pass.
4. **On your local machine,** tag the release number: `git tag v<release version>`, e.g., `git tag v1.2.0`
   - **THIS IS NOT THE TAGGED COMMIT WE WILL DISTRIBUTE, IT IS ONLY FOR TESTING.**
   - **DO NOT PUSH THIS TAG TO UPSTREAM.**
5. Test publishing to PyPI.
   - this should "just work" if it does not, fix any issues, retag (`git tag -d` then `git tag`), and try again
   - note, you need an account on https://test.pypi.org
6. On your local machine, delete the testing tag.
7. On Github, merge the RC PR into `'master'`.
8. On your local machine, switch to the now updated master branch:
   `git checkout master` and `git pull <upstream> master`,
   where <upstream> is your local name for the IIASA remote.
9. Tag the release number: `git tag v<release version>`, e.g., `git tag v1.2.0`
   - For ixmp, `versioneer` automatically updates the version number based on the tag.
   - This is now the official tagged commit.
10. Push the tag upstream: `git push upstream --tags`
11. Publish to PyPI.
    - this will make wheels that all us to be installed via `pip install`
12. Make a new release on Github
    - Make sure that you choose the same tag name as was used earlier
    - Copy the markdown from `RELEASE_NOTES.md` into the release description box
13. Update on conda-forge:
    - A PR should automatically be opened by the bot after the Github release
    - confirm that any new depedencies are added there
14. Announce it on our mailing list/Google group.
    - Again, just copy the now rendered HTML from the Github release directly in the email
15. Confirm that the doc page is updated to the latest release.