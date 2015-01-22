Place your useful code snippets here for the benefit of others.
* Your C++ tricks
* Techniques that need highlighting even if they are in the docs already
* Snippets may later migrate into documentation


***
**Element-wise product of matrices**. Remember that m1*m1 is a linear algebra matrix multiplication.

```c++
matrix<double> m1(2,2);
m1.array()*m1.array();
```

***
**Saving and loading objects created by `MakeADFun`**

After saving an object `obj` created by `MakeADFun` the external pointers are lost, i.e. all functions in he list cannot be directly used. Running `retape` re-creates all external pointers.

```R
## Creating an object, saving it and deleting it.
obj <- MakeADFun(data, parameters)
save(obj, "temp.RData")
rm(obj)

## After loading and object, `retape` has to be used to re-create external pointers
load("temp.RData")
## obj$fn(), obj$report() fail to run because of NULL pointers
obj$retape()
obj$fn() ## Works!
obj$report() ## Also works.
```

***
Next snippet...