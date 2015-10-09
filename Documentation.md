The TMB documentation consists of three parts:
* **R functions** are documented as an ordinary R package
  * You can type `help(MakeADFun)` in R to get help on a function.
  * You can build a pdf file of all the R documentation (see main readme file).
* **C++ functions** 
  * Referred to as API. Docs are generated directly from source code using Doxygen.
  * You need to manually run doxygen to build the docs (see main readme file). 
  * There exists a precompiled version of the docs: [C++ function documentation (API)](http://folk.uib.no/hsk021/tmbdoc/), but this will not always contain the latest changes to the source code.
  * [Things you should NOT do in TMB](Things-you-should-NOT-do-in-TMB)
* **Example collection** When you download TMB from github (by cloning or getting the zip file) you automatically get a large collection of [examples](https://github.com/kaskr/adcomp/tree/master/tmb_examples).
  * Examples are placed in the folder `tmb_examples`.
  * Each example has two parts: `.R` and `.cpp` file.
  * To run the mvrw example, say, type in R: `source("mvrw.R")`.