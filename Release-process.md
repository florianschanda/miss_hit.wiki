# MISS_HIT Release Process

Prepare:
* Run all checks with a simple `make`
* Run `make release` (this removes `-dev` from the version, and updates changelog/docs)
* Carefully review and then `git push`

Release:
* Issue release on GitHub with `make github_release`
* Issue PyPI packages with `make upload_main`
* Create [zenodo release](https://zenodo.org/deposit)

Post-release version bump:
* Run `make bump`
* Review and then `git push`
