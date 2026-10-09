Follow this procedure to create a new release.

## Preparation
* Choose the version number `x.y.z` for the next release:
  - Bump the patch version `z` for bug fixes and smaller changes that don't affect the API, ABI or library behavior.
  - Bump the minor version `y` for moderate changes that keep the API backwards-compatible. Breaking API or ABI changes
    can be acceptable, but need a clear mention in the release notes.
  - Bump the major version `x` for larger structural changes like major API rewrites or breaking changes.
* Check if all issues corresponding to the release are closed. Postpone issues to a later release, if necessary.
* Create the release branch `release/x.y.z`.

## On the release branch

* Bump the version number in `configure.ac`: Set `nfft_version_major`, `nfft_version_minor`, and `nfft_version_patch` to `x`, `y`, and `z`, respectively.
* ABI changes: Check if `SHARED_VERSION_INFO` needs to be bumped in `configure.ac`. Any ABI changes, even if backwards compatible, require an update. A coding agent can help with making this decision by analyzing all commits on the release branch since the last release.
* Update `ChangeLog` with the changes for this release: Copy the release notes from the corresponding GitHub release draft that should have been created automatically when the release branch was created. Adjust wording et cetera as needed. We use https://keepachangelog.com/en/1.1.0/ with the addition of a `Chores` section for things like docs, GH workflow changes.
* Update the documentation, if necessary.

## Testing

* At any time, create a new release candidate (automatically numbered 1,2,...) by running the `Release` workflow on the release branch manually in the web UI, or via the GitHub CLI:
  ```bash
  gh workflow run release.yml --ref release/x.y.z  # Creates the next RC x.y.z-rcN.
  ```
  This tags a new release candidate and creates a corresponding GitHub release marked as pre-release.
* Run all tests from the Github Release Assets (`nfft-x.y.z-rcN.tar.gz`).
* Test the build scripts (`windows-build-mex.sh`, `linux-build-mex.sh`, and `macos-build-mex.sh`) and update if necessary.
* Perform exhaustive unit tests (configure with `--enable-exhaustive-unit-tests`) with Matlab on both Windows and Linux.
* Check that the doxygen documentation is present in `doc/html`.
* Repeat this process until all issues have been resolved.

## Create the release

* On your local host, finish the release as per GitFlow:
  - Merge the release branch `release/x.y.z` to `master`: `git checkout master && git merge release/x.y.z`
  - Create an annotated tag off `master` with comment `x.y.z`: `git tag -a "x.y.z" -m "x.y.z"`
  - Merge the release branch to develop (merge conflicts possible): `git checkout develop && git merge release/x.y.z`
  - Delete the release branch: `git branch -D release/x.y.z`
  - Push local changes to GitHub: `git push origin develop master x.y.z :release/x.y.z`
* Create the final GitHub release by running the `Release` workflow on the master branch manually in the web UI, or via the GitHub CLI:
  ```bash
  gh workflow run release.yml --ref master  # Creates the final release x.y.z.
  ```
* Add release to the webpage
* Build the binaries and add them to the webpage
* Add the current doxygen documentation to the webpage, if it changed

## Afterwards
* Merge branch `master` into  `develop`
* Bump `NFFT_VERSION` in `configure.ac`
