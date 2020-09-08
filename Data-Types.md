We support six different types of parameters: ```Scalar```, ```Vector```, ```Matrix```, ```Set```, ```Sequence``` and ```Function```.

# Scalar
Scalar is be defined as follows.
```
scalar_type = 'scalar' | 'ℝ' | 'ℤ';
```
```ℝ``` represents real value and ```ℤ``` means integer. Keyword ```scalar``` is the same as ```ℝ```
# Vector
Vector is be defined as follows.
```
vector_type = 'vector' {hspace} '(' {hspace} dimension {hspace}')'
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} '(' {hspace} dimension {hspace}')'
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} dimension
    ;
```
We can use ```ℝ``` and ```ℤ``` to specify data type in vector. Keyword ```vector``` means real type. ```dimension``` tells the size of vector.
# Matrix
Matrix is be defined as follows.
```
matrix_type = 'matrix' {hspace} '(' {hspace} dimension  {hspace} ',' {hspace} dimension {hspace}')'  {{hspace}+ matrix_attribute}
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} '(' {hspace} dimension  {hspace} '×' {hspace} dimension {hspace}')'  {{hspace}+ matrix_attribute}
    ;
```
The grammar is similar to Vector, we need two ```dimension``` to specify the matrix.
# Set

# Sequence

# Function