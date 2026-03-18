Optimization in Gaalop can be done with or without the usage of the symbolic algebra system Maxima.

# Syntax
The character "!" as a prefix of the variable which is assinged to an expression activates an optimization which deletes all multivector components which are not used in the following expressions. A sometimes unwished consequence of using this prefix is that in combination with using the flag "optInserting" the assignment is not inserted/unrolled into the exressions marked with the prefix "?" any more. Instead only the assiged variable is used.

Typically the last line starts with an "?" to mark that all components of the corresponding multivector are the output.

# Implementation
With Maxima the so called "ratsimp()" function (rational simplify) is used. This simplifies algebraic expressions, especially rational functions (fractions with polynomials), by combining terms over a common denominator and canceling common factors, transforming them into a single, compact fraction of two polynomials. It automatically applies algebraic rules, puts expressions in a standard form (like \(a/b\)), and can simplify complex fractions, often used after operations like addition or multiplication of rational parts to get a neat, combined result.

All optimizations with/without Maxima are done globally over the complete abstract expression tree. That´s why a lot of memory is needed to do the optimization which is currently the main memory limitation.

# Common Subexpression Elimination (CSE)

It turns out, that compiled geometric algebra algorithms often contains common subexpressions. If a term occurs more than once, a storage of the computed term into a variable can save recomputation, and this can lead to a faster execution time. On the other side using CSE increases the memory footprint.

Since GAALOP v.2.2.6, common subexpression elimination is integrated in GAALOP. 
The common subexpression elimination is disabled by default. It can be enabled in three ways:
- in the GUI on the configuration tab "Table-Based Approach" by the option "optGCSE"
- By using the command line option "--opt-gcse"
- Via CMake option "optGCSE" when using the GAALOP Precompiler

## Implementation

Implementation is done by plain Java but optionally the symbolic algebra system Maxima can be used to find more common subexpressions.

# One Expression Removal

If the destination variable of an assignment is used exactly once, this usage can be replaced by the value of the assignment, and the assignment can be removed.

This optimization reduces only the code size. It does not increase the performance. 

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optOneExpressionRemoval".

# Constant Propagation

Constant propagation searches variables, whose values are known at compile time, e.g. they are the destination of an constant assignment. The reading usage of this variable can be replaced by the constant value. Further application of the constant folding optimization may bring further performance improvement.

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optConstantPropagation".

# Inserting

Using the store result nodes for marking to evaluate immediately. This procedure can be very expensive to compile time. 

Be carefule: Previously defined assignments which are marked with the prefix "!" are not inserted.

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optInserting".

## Implementation 

The reason that this procedure is not possible in all cases is, that for a large script e.g. with only one StoreResultNode at the end of the script all non-marked assignments were inserted in the assignment with the StoreResultNode.getValue() as destination variable. The expression can be very long. Possible too long for the java code limit per method (65535 bytes). Splitting isn´t trival except of splitting the methods between two assignments, so the using of store result nodes can be expensive to compile time.

# Eliminate unused assignments

This is also known as Dead code elimination. Since the compiler knows at compile time, which blades of which variables are outputted, the compiler is able to decide, which blades are used for which output blade.
If a destination variable is not used to calculate an outputted blade, it is not needed to perform the assignment and so it can be removed.

## Implementation
A popular way of implementation of the dead code elimination is the mark&sweep method. At first, all assignments of outputted blades (in literature, they are called critical operations) are marked including all operands to calculate the value of an assignment. After this mark pass, all non-marked operations are removed.

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optUnusedAssignments".