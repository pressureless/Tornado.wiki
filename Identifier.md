Identifiers are used in two ways, with or without subscripts. 
# Identifier without subscripts
Identifiers can be composed of single character or multiple characters wrapped by backticks.

For single character, in addition to any ascii character, we support three unicode types: Letter ```lowercase```, ```uppercase``` and ```other```. 

If we use backticks, then the content can be any strings except backtick symbol.

```
identifier_alone = !KEYWORDS /[A-Za-z\p{Ll}|\p{Lu}|\p{Lo}]/ | '`' /[^`]*/ '`'
```


# Identifier with subscripts
Identifier with subscripts usually represents an item in a sequence or matrix. 
```
identifier_with_subscript = identifier_alone '_' identifier_alone {identifier_alone};
```
If it's used inside the where block, then the parameter will be a sequence of specific type.
