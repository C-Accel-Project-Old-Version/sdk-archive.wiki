1. Update ‘version’ for SDK and api
    1. in setup.cfg update version to whatever the new version we want
1. Merge develop branch into master branch on GitHub
1. Deploy new release to [GitHub](https://github.com/C-Accel-CRIPT/cript/releases)
1. Clone repo
    1. git clone` CRIPT SDK Repository
1. Checkout to master branch
    1. `git checkout master`
1. Install dependencies to build and to push to Pypi
    1. `pip install build`
    1. `pip install twine`
1. Build the package
1. `Python -m build`
1. Deploy with twine
    1. `twine upload dist/*`













