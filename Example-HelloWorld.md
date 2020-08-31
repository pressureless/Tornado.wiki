The skeleton of a correct input file contains a sequence of statements followed by the keyword ’where’ after which there exist the parameters.

```
C = A + B 

where

A: matrix(3,2) 
B: matrix(3,2)
```

Different statements in I LA should be sepa- rated by a line or a semicolon, so are the param- eters. When compiling the source code, I LA will use the file name as the name of the output func- tion. For some languages like Python with Numpy, we even create a helper function that generates corresponding random data as the parameters, thus we can call the output function with those param- eters in main function. It will teach the user how to use the function.