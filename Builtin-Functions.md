GAALOP comes with some builtin functions.

| Name | Arguments | Description |
| - | - | - |
| coefficient | multivector *source*,<br>blade *blade* | Copies the component of *source*, which is defined by the the blade *blade*, to the scalar component of the destination multivector


# coefficient
Copies the component of *source*, which is defined by the blade *blade*, to the scalar component of the destination multivector.
## Examples
```gaalopscript
m      = e1 + 2*e2 + 3*e1^e2;
?a1    = coefficient(m, e1);       // -> a1[0] = 1
?a2    = coefficient(m, e2);       // -> a2[0] = 2
?a3    = coefficient(m, e1^e2);    // -> a3[0] = 3
?arev3 = coefficient(m, e2^e1);    // -> arev3[0] = -3
?a4    = coefficient(m, e1^e3);    // -> a4[0] = 0
```

# functions of multivector arguments
invert (inverts the multivector)

# trigometric functions of scalars
acos, asin, atan, cos, sin, tan

# base functions of an scalar argument
sqrt, log, floor (largest integer number that is smaller or equal to the given scalar value), exp, ceil (smalles integer value that is larger or equal to the given scalar value)

# base functions of an integer argument
fact (factorial of an integer number)