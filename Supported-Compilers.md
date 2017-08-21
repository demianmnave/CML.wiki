CI tested:
- VS 12 (2013)
- VS 14 (2015)
- VS 15 (2017)
- XCode 7.3
- XCode 8.3
- Clang-4.0
- Clang-5.0
- g++-6

Locally tested:
- VS 15 (2017) with Clang-5.0 (`cmake -T LLVM-vs2014`)
  Note: this relies on binary compatibility between VS 2015 and VS 2017, since Clang-5.0 does not yet fully integrate with VS 2017.