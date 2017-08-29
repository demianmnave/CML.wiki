#### Continuous Integration ####

AppVeyor:

[![Build status](https://ci.appveyor.com/api/projects/status/r3l3xnhxe8djjimg/branch/master?svg=true)](https://ci.appveyor.com/project/demianmnave/cml/branch/master)
- VS 12 (2013)
- VS 14 (2015)
- VS 15 (2017)

TravisCI:

[![Build Status](https://travis-ci.org/demianmnave/CML.svg?branch=master)](https://travis-ci.org/demianmnave/CML/builds)
- XCode 7.3
- XCode 8.3
- Clang-4.0
- Clang-5.0
- g++-6

#### Locally Tested
- VS 15 (2017) with Clang-5.0 (`cmake -T LLVM-vs2014`)
  Note: this relies on binary compatibility between VS 2015 and VS 2017, since Clang-5.0 does not yet fully integrate with VS 2017.