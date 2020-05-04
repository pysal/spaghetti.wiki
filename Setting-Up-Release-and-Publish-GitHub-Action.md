# Setting Up Release and Publish GitHub Action

## Resources
 * [`pypa/gh-action-pypi-publish`](https://github.com/pypa/gh-action-pypi-publish)
 * PyPI [token generation](https://pypi.org/help/#apitoken)
 * [`git tag`](https://git-scm.com/book/en/v2/Git-Basics-Tagging)


## Examples
 * [`spatialucr/geosnap`](https://github.com/spatialucr/geosnap/blob/master/.github/workflows/upload_package.yml)
 * [`pysal/spaghetti`](https://github.com/pysal/spaghetti/blob/master/.github/workflows/release_and_publish.yml)

## General Workflow
 * set up GHA - release in branch
   - generate PyPI api token
   - set up GH secret in origin & upstream
   - fill in / adjust workflow `.yml` as necessary
 * create PR from origin --> upstream
 * push tag to origin
 * make sure everything passes and creates PyPI release
 * merge upstream PR
 * bump version once more and rebuild docs
 * push commit of docs directly upstream
 * push tag directly upstream

## Creating a New Release

* push a tag with `v` prefix directly upstream. Thats it. (Make sure to push the tag directly upstream, otherwise you risk the workflow running on your personal fork, in which a pypi release will be created with the current version number. If that happens, the workflow will fail upstream because pypi will reject a package with the same version number