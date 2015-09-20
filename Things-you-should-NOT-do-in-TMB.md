* Do not use `if(x)` if `x` is a `PARAMETER`, or is derived from a parameter. TMB will remove the hole if-statement and hence produce surprising results. 
