# Common Subexpression Elimination (CSE)

It turns out, that compiled geometric algebra algorithms often contains common subexpressions. If a term occurs more than once, a storage of the computed term into a variable can save recomputation, and this can lead to a faster execution time. On the other side using CSE increases the memory footprint.

Since GAALOP v.2.2.6, common subexpression elimination is integrated in GAALOP. 
The common subexpression elimination is disabled by default. It can be enabled in three ways:
- in the GUI on the configuration tab by the option "optGCSE"
- By using the command line option "--opt-gcse"
- Via CMake option "optGCSE" when using the GAALOP Precompiler

## Implementation

Implementation is done by plain Java but optionally the symbolic algebra system Maxima can be used to find more common subexpressions.

# One Expression Removal

# Constant Propagation

# Inserting