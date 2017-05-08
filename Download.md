# CRAN (all platforms)

In R type:

```R
install.packages("TMB")
```

You will also need compiler tools.

## Windows - installing required tools

On Windows install the [Rtools](http://cran.r-project.org/bin/windows/Rtools/) matching your R-version.
Remember to

* Mark the check box that allows the installer to modify your `PATH`.
* Restart R after installing Rtools.

## Test the installation

```R
library(TMB)
## Optionally:
## precompile()
runExample(all=TRUE)
```

## Run the example suite

To get the [full suite of examples](https://github.com/kaskr/adcomp/tree/master/tmb_examples) run:

```R
download.file("https://github.com/kaskr/adcomp/archive/master.zip", "adcomp-master.zip")
unzip("adcomp-master.zip")
```

Change directory

```R
setwd("adcomp-master/tmb_examples")
```

and run e.g. the `sam` example by

```R
source("sam.R")
```
