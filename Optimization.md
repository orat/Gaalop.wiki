Optimization in Gaalop can be done with or without the usage of the symbolic algebra system Maxima.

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

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optOneExpressionRemoval".

# Constant Propagation

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optConstantPropagation".

# Inserting

Using the store result nodes for marking to evaluate immediately. This procedure can be very expensive to compile time. 

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optInserting".

# Eliminate unused assignments

It can be enabled in the GUI on the configuration tab "Table-Based Approach" by the option "optUnusedAssignments".

## Implementation 

The reason that this procedure is not possible in all cases is, that for a large script e.g. with only one StoreResultNode at the end of the script all non-marked assignments were inserted in the assignment with the StoreResultNode.getValue() as destination variable. The expression can be very long. Possible too long for the java code limit per method (65535 bytes). Splitting isn´t trival except of splitting the methods between two assignments, so the using of store result nodes can be expensive to compile time.