Vectors and matrices are the core parts in our language. We'll show how to define and use them.
# Normal matrix
Matrix type is defined in 

# Number matrix
Number matrix is defined as follows.
```
number_matrix
    = ('0' | '1') '_' (integer | identifier) {',' (integer | identifier)}
    | ('0' | '1') '_' '(' {hspace}  (integer | identifier) { {hspace} (','|'×') {hspace} (integer | identifier)} {hspace} ')'
    | 'I' '_' (integer | identifier)
    ;
```
Number matrix can only be used inside the block matrix. It's convenient to represent some sub matrices consisting of numbers. For example, the identity matrix and zero matrix.