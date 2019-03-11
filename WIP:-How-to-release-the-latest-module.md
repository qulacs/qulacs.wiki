dist/
change version i.e. v0.1.0 to v0.1.1
rm v0.1.0.gzip

create module

test

install homebrew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
Ref:
https://treehouse.github.io/installation-guides/mac/homebrew

Install CMake
brew install cmake

Install gcc # version 7 or later
brew install gcc@7

Install qulacs
pip install --index-url https://test.pypi.org/simple/ qulacs

twine upload dist/*