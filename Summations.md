Summation is easy to use in our language.
```
sum_operator
    = SUM '_' identifier_alone {hspace}+ term
    | SUM '_(' {hspace} identifier_alone {hspace} 'for' {hspace} if_condition {hspace} ')' {hspace}+ term
    ;
```
We use ```identifier_alone``` to specify the subscript of summation. In addition, we can add if conditions to limit the subscript.