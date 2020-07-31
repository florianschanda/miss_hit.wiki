# MISS_HIT Release Process

Prepare:
* Run all checks with a simple `make`
* Run `make release` (this removes `-dev` from the version, and updates changelog/docs)
* Push the release with `git push`

Release:
* Create [release](https://github.com/florianschanda/miss_hit/releases/new) on GitHub. Text should be the changelog entries for this release.
* Run `make package` to create PyPI package, followed by `make upload_main`
* Create [zenodo release](https://zenodo.org/deposit)

Post-release version bump:
* Edit `version.py` and set a new version with `-dev`
* Update `CHANGELOG.md` (to be automated)
* Run `make doc`
* Commit