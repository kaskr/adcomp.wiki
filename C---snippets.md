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
Next snippet...