# How to use our tool
We provide two ways to use our tool: the command line and the GUI.

## The command line
The -h and –help parameters provide full usage information:
```
$ python3 linear_algebra.py -h
usage: linear_algebra.py [-h] [-o OUTPUT] [--GUI] [input [input ...]]

I heart LA

positional arguments:
  input

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT, --output OUTPUT
                        Type of output languages
  --GUI                 Editor for {}
```

The GUI will show up as long as ```--GUI``` option exists. In this case, if there's an input file, the GUI will load the file and compile the content automatically.

## The GUI

# The skeleton of a valid input

The input file consists of four parts: ```directives```, ```statement```, the keyword ```where``` and ```parameters```. We take the following example to show the usage.
```
from trigonometry: sin

B = sin(a)

where

a: scalar: angle 
```

We use line or semicolon as separator between different parts. For all the parts, only statement is required, the other three are optional. 

Directives are always at the beginning of the source code. If we're going to import functions from libraries, we have to add associated directives.

