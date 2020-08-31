There're many common functions in Linear algebra. In order to make them easy for users to call in different languages, we provide some of them as builtin functions. 

We categorize them into two types: functions that can be call directly or functions that require an import directive.

# Functions that can be called directly

Some functions are too common that there's no need to put them into a separate package. Here is the list of them.
```
exp_func = 'exp' '(' {hspace} expression {hspace} ')'
log_func = 'log' '(' {hspace} expression {hspace} ')'
ln_func = 'ln' '(' {hspace} expression {hspace} ')'
sqrt_func = 'sqrt' '(' {hspace} expression {hspace} ')'
```
The parameter for all the four functions can only be scalar value.

# Functions that need an import directive

For now, we only support the trigonometry library, here is the list of them.
sin,asin,cos,acos,tan,atan,atan2,sinh,asinh,cosh,acosh,tanh,atanh,cot,sec,csc
```
exp_func = 'exp' '(' {hspace} expression {hspace} ')'
log_func = 'log' '(' {hspace} expression {hspace} ')'
ln_func = 'ln' '(' {hspace} expression {hspace} ')'
sqrt_func = 'sqrt' '(' {hspace} expression {hspace} ')'
```

In order to use them, we need to import them at the beginning of the input file.
```
import = 'from' {hspace}+ package {hspace} ':' {hspace} names {{hspace} ',' {hspace} names};
```
