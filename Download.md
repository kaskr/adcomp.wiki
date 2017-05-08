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
