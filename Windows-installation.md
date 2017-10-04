# Installation of TMB on Windows

1. Ensure that latest version of Rstudio, R & Rtools are installed and can be accessed through Rstudio
    a. If not, uninstall R & Rtools
    b. Check if Rtools folder exists and if so, delete
2. Install latest version of R
3. Install compatible version of Rtools available on CRAN; during installation
    a. Unclick 32 bit Rtools
    b. Click edit system PATH; should have 
        i. `c:\Rtools\bin;`
        ii. `c:\Rtools\mingw_64\bin;`

Note that having `c:\Rtools\mingw_32\bin;` in the path as well as the  `_64\bin` in the path works for TMB but creates a conflict with ADMB.

4. Open R and type `install.packages("TMB")`
    a. This installs the TMB package
5. If there are matrix package inconsistencies, re-install as `install.packages("Matrix")`.
6. Check that TMB runs in R.
    a. Open test files (e.g. linreg files) and ensure that TMB runs
    b.  After running one model, execute `precompile()`; next model run will complete precompilation
    c. When installing and upgrading R & Rtools, make sure all `.o`, `.0s` and `.dll` files from previous models are removed. They will no longer be compatible with the upgrades
