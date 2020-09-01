Identifiers are used in two ways, with or without subscripts. 
# Identifiers without subscripts
Identifiers can be composed of single character or multiple characters wrapped by backticks.

For single character, in addition to any ascii character, we support three unicode types: Letter ```lowercase```, ```uppercase``` and ```other```. 

If we use backticks, then the content can be any strings without backtick symbol.

```
identifier_alone = !KEYWORDS /[A-Za-z\p{Ll}|\p{Lu}|\p{Lo}]/ | '`' /[^`]*/ '`'
```


# Identifiers with subscripts
```
identifier_with_subscript = identifier_alone '_' identifier_alone {identifier_alone};
```