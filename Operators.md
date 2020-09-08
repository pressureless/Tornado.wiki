In addition to the normal operators like addition, subtraction, multiplication, division, summation, we list other operators here.

# Power
```
power_operator = factor {hspace} '^T'
    | factor {hspace} '^(-1)'
    | factor {hspace} '^' {hspace} factor
    ;
```

# Norm
```
norm_operator = ('||' {hspace} expression {hspace} '||'
    | '‖' {hspace} expression {hspace} '‖'
    | '|' {hspace} expression {hspace} '|')
    [
    ( '_' (integer|'F'|'*'|'∞'|identifier_alone) '^' factor)
    | ( '_' (integer|'F'|'*'|'∞'|identifier) )
    | ( '_(' (integer|'F'|'*'|'∞'|identifier) ')' ['^' factor])
    | ( '^' factor ['_' (integer|identifier|'*'|'∞')] )
    ]
    ;
```

# Inner Product
```
inner_product_operator = (('<' {hspace} expression {hspace} ',' {hspace} expression {hspace} '>')
    | ('⟨' {hspace} expression {hspace} ',' {hspace} expression {hspace} '⟩'))
    {'_' identifier}
    ;
```

# Frobenius Product
```
frobenius_product_operator = factor {hspace} ':' {hspace} factor;
```

# Hadamard Product
```
hadamard_product_operator = factor {hspace} '○' {hspace} factor;
```

# Cross Product
```
cross_product_operator = factor {hspace} '×' {hspace} factor;
```

# Kronecker Product
```
kronecker_product_operator = factor {hspace} '⨂' {hspace} factor;
```

# Dot Product
```
dot_product_operator = factor {hspace} '⋅' {hspace} factor;
```

# Integral Operator

# Transpose Operator
```
trans_operator = factor 'ᵀ';
```
We support two methods to define transpose operator. Either normal ```^T``` in ```power``` operator or a unicode ```ᵀ```

# Solver Operator
This operator allows users to solve an linear equation.
```
solver_operator = identifier {hspace} '\' {hspace} identifier;
```
