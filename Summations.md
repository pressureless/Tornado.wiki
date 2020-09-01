Summation is easy to use in our language.
```
sum_operator
    = SUM '_' identifier_alone {hspace}+ term
    | SUM '_(' {hspace} identifier_alone {hspace} 'for' {hspace} if_condition {hspace} ')' {hspace}+ term
    ;
```