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
  --GUI                 Editor for I heart LA
```

The GUI will show up as long as ```--GUI``` option exists. In this case, if there's an input file, the GUI will load the file and compile the content automatically.

## The GUI

# The skeleton of a valid input

The input file consists of four parts: directives, expressions, the keyword ```where``` and the parameters. We take the following example to show the usage.
```
from trigonometry: sin

B = sin(a)

where

a: scalar: angle 
```
