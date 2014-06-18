### Guidelines
For developers with write access to the adcomp repository:
* *Never push changes directly to the master branch*. Development must be performed on a separate branch (named by e.g. developers name or the topic of change) which is pushed to the adcomp repository.
* When code is ready, send request to review and merge into the master branch.
* The following tests must be performed before changes can be merged:
  * `cd tmb_examples;make clean;make` must pass.
  * The file REPORT.md must be inspected for inaccuracies and performance regressions.
  * `runExample(all=TRUE)` must pass.
  * Above should be tested with both gcc and clang on linux.
  * Tests should also be run on Windows and OSX.

Conventions
* Text files should have Unix line endings. Check with `file` command from command line.
* Text files should not be executable.

### Description of branches
Describe the branches you work on here...
