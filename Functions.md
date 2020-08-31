The definition of function type is as follows.
```
params_separator = ','|';'|'x'|'×';

params_type = matrix_type | vector_type | scalar_type;

function_type = ((params_type {{hspace} params_separator {hspace} params_type})|empty:'∅'|'{'{hspace}'}') {hspace} 
('→'|'->') {hspace} params_type;
```