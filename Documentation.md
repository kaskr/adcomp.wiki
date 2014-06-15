The TMB documentation consists of three parts:
* **R functions** are documented as an ordinary R package
  * You can type `help(MakeADFun)` in R to get help on a function.
  * You can build a pdf file of all the R documentation (see main readme file).
* **C++ functions** are documented via [Doxygen](http://en.wikipedia.org/wiki/Doxygen)
  * Referred to as API. Docs are generated directly from source code.
  * You need to manually run doxygen to build the docs (see main readme file). 
  * There exists a precompiled version of the docs: [C++ function documentation (API)](http://www.imm.dtu.dk/~kaskr/tmbdoc/ ), but this will not always contain the latest changes to the source code.
* **Example colletion** When you download TMB from github (by cloning or getting the zip file) you automatically get a large collection of examples.
  * Examples are placed in the folder `tmb_examples`.
  * Each example has two parts: `.R` and `.cpp` file.
  * To run the mvrw example, say, type in R: `source("mvrw.R")`.