Thanks for considering contributing to TTK!
Please find below a few guidelines that will help you integrate some new code in TTK seamlessly.

1. Code formatting
* clang-format -i -style=file core/*/*/*h core/*/*/*cpp core/*/*/*inl standalone/*/*/*cpp
* git pre-commit hook

2. Continuous integration
* use travis-ci (linux), app-veyor (windows), your PR will not be merged if it fails this step.
* ttk source tree already configured. signup to both sites, connect your github account to get on-commit build check on your fork

3. Submitting a new module
* see the guidelines for designing a new module (wiki-page)
* submit a pull-request with an example to https://github.com/topology-tool-kit/ttk-data:
  - provide new data sets if needed.
  - 
* make a PR to https://github.com/topology-tool-kit/ttk-data with an example data set and an example paraview state file (we will use that for testing and demoing the feature). 

4. General guidelines for designing a new module
* scripts/