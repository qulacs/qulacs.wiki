Prerequisite:
You need an account for each of `PyPi` and `Test.PyPi`.
You also need to have rights to upload module for `PyPi` and `Test.PyPi`.

Create a source distribution by:
```
$ python setup.py sdist
```
See [python source distribution]()

Modify `setup.py` to update the version (i.e. v0.1.0 to v0.1.1)

Remove legacy version of `tar.gz` in `dist` directory e.g. `dist/Qulacs-*.*.*.tar.gz`

```
python -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

Install `homebrew`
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

Install `qulacs` by:
```
pip install --index-url https://test.pypi.org/simple/ qulacs
```

Then upload module to `PyPi`:
```
twine upload dist/*
```