# Function Type
The definition of function type is as follows.
```
params_separator = ','|';'|'x'|'×';

params_type = matrix_type | vector_type | scalar_type;

function_type = ((params_type {{hspace} params_separator {hspace} params_type})|'∅'|'{'{hspace}'}')
{hspace} ('→'|'->') {hspace} params_type;
```

The type of parameters and return value in a function can only be ```matrix```, ```vector``` or ```scalar```. If a function requires no parameters, we use `{}` or `∅` to represent. 

We support four different separators among the parameters, they can be mixed. Every function must contain a single return value. 

We show several function types inside the ```where``` block as follows.
```
f: {} -> ℝ^(2 × 2): a function that takes no parameters and returns a matrix
g: ℝ^(2) -> ℝ^(2 × 2): a function that takes one vector as parameter and returns a matrix
h: scalar, scalar -> ℝ : a function that takes two scalar parameters and returns a scalar
```

# Template parameters
Parameters like matrix, vector may have symbols as the dimension, if the symbols are not defined elsewhere, then such parameter is regarded as a template parameter, meaning the input can be any dimension. Otherwise we have to check the dimension be corresponding to other parameters in where block that use the same symbol.
 for  symbols functions in where block, we can use 

# Function Usage
The way to call a function in our language is straightforward.
```
function_operator = func_id '(' {{hspace} expression {{hspace} params_separator {hspace} expression}} {hspace}')';
```
In our language, whether an identifier is a function or not is decided according to the ```where``` block.

