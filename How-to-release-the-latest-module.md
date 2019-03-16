# Prerequisite
* You need an account for each of `PyPI` and `Test.PyPI`
* You also need to have rights to upload module for `PyPI` and `Test.PyPI`

# Pull request from `dev` to `master`
Create pull request from `dev` to `master` and wait till `Travis-CI` build success.
See the status, for instance, [here](https://travis-ci.org/qulacs/qulacs/builds/504714594)

# Create source distribution
Modify `setup.py` to update the version (i.e. v0.1.0 to v0.1.1)

Then create a source distribution by:
```
$ python setup.py sdist bdist_wheel
```
See [python source distribution]()

Remove legacy version of `tar.gz` in `dist` directory e.g. `dist/Qulacs-*.*.*.tar.gz`

Then upload module to `Test.PyPI`:
```
python -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

# Install `homebrew`, `cmake`, and latest `gcc`
In case you don't have `homebrew` and `gcc` later than ver. 7, 
install `homebrew`
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Ref:
[Homebrew](https://treehouse.github.io/installation-guides/mac/homebrew)

Install `CMake` See [also](http://macappstore.org/cmake/)
```
brew install cmake
```

Install `gcc` # version 7 or later
```
brew install gcc@7
```

# Install `qulacs`
Install `qulacs` by:
```
pip install --index-url https://test.pypi.org/simple/ qulacs
```

# Upload module to `PyPI`
Then upload module to `PyPI`:
```
twine upload dist/*
```