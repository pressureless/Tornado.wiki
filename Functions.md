The definition of function type is as follows.
```
params_separator = ','|';'|'x'|'×';

params_type = matrix_type | vector_type | scalar_type;

function_type = ((params_type {{hspace} params_separator {hspace} params_type})|'∅'|'{'{hspace}'}')
{hspace} ('→'|'->') {hspace} params_type;
```

The parameter type of a function can only be ```matrix```, ```vector``` or ```scalar```. If a function requires no parameters, we use `{}` or `∅` to represent. 