### Guidelines
Developers without write access to the adcomp repository can contribute with code or documentation by forking the project and sending a pull request once the code has been changed.

For developers with write access to the adcomp repository:
* The master branch should be stable and never get into a broken state. Therefore: *Never push changes directly to the master branch*. Development must be performed on a separate branch (named by e.g. developers name or the topic of change) which is pushed to the adcomp repository.
* When code is ready, send request to review and merge into the master branch.
* The following tests must be performed before changes can be merged (to ensure nothing is broken on any platforms):
  * `cd tmb_examples;make clean;make` must pass.
  * The file REPORT.md must be inspected for inaccuracies and performance regressions.
  * `runExample(all=TRUE)` must pass.
  * Above should be tested with both gcc and clang on linux.
  * Tests should also be run on Windows and OSX.

Conventions
* Text files should have Unix line endings. Check with `file` command from command line that output looks like e.g. `sdv_multi.cpp: ASCII C program text` without `CR+LF`.
* Text files should not be executable.

### Description of branches
Describe the branches you work on here...
