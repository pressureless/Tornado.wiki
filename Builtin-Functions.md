There're many common functions in Linear algebra. In order to make them easy for users to call in different languages, we provide some of them as builtin functions. 

We categorize them into two types: functions that can be call directly or functions that require an import directive.

# Functions that can be called directly

Some functions are too common that there's no need to put them into a separate package. Here is the list of them.

log, ln, exp, sqrt
```
exp_func ='exp' '(' {hspace} param:expression {hspace} ')'
log_func ='log' '(' {hspace} param:expression {hspace} ')'
ln_func ='ln' '(' {hspace} param:expression {hspace} ')'
sqrt_func = 'sqrt' '(' {hspace} param:expression {hspace} ')'
```


# Functions that need an import directive

For now, we only support the trigonometry library, here is the list of them.
sin,asin,cos,acos,tan,atan,atan2,sinh,asinh,cosh,acosh,tanh,atanh,cot,sec,csc

In order to use them, we need to import 