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

We show several function types inside the where block as follows.
```
f: {} -> ℝ^(2 × 2): a function that takes no parameters and returns a matrix
g: ℝ^(2) -> ℝ^(2 × 2): a function that takes one vector as parameter and returns a matrix
h: scalar, scalar -> ℝ : a function that takes two scalar parameters and returns a scalar
```

# Function Usage
The way to call a function in our language is straightforward.
```
function_operator = func_id '(' {{hspace} params+:expression {{hspace} separators+:params_separator {hspace} params+:expression}} {hspace}')';
```
In our language, whether an identifier is a function or not is decided according to the where block.
