This document outlines the development of Geometric Algebra (GA) in Python. 

## Motivation 
Argument to create yet another GA implementation. 

For engineers and scientists to make use of Geometric Algebra they require computational support for the new data-types and operations GA introduces. In recent years Python has become a dominant language in the field of scientific and engineering software development, making it a suitable language for a GA implementation.

Why python?
1. Significant number of scientists and engineers have moved to python. (community)
2. Python has scientific ecosystem (integration)
2. Syntax can become readable, so code looks like the math.
2. Python's performance problems are being solved.

Currently, there is no suitable GA module in python which supports the exploratory computing paradigm, as is generally used by scientific python community. 

## Desired Features

1. Arbitrary GA's up to reasonable dimensions, like 10.
2. Syntax must resemble math, not code. ie, 

        v.rotate( Biv::xy * .25 ) # nope 
        v = R*v*~R # yep 

2. Should act like the rest of exploritory computing stack numpy/scipy/pandas
2. Installable form PyPi and conda.  
2. Performance. 8D GA's should no take 10s to instantiate. *need to spec this* 

## Context
There have historically been many GA implementations, some by mathematicians, some by computer scientists. 
A good outline of difficulties and methods to create GA implementation are made in ["Geometric Algebra and its Application to Computer Graphics"](http://www.gaalop.de/dhilden_data/CLUScripts/eg04_tut03.pdf)

Also, important is Pablo Colapinto's work  (available  [here](http://versor.mat.ucsb.edu/)).

## Existing/Related Modules 
* [clifford](https://github.com/arsenovic/clifford) : this package!
* [quaternion](https://github.com/moble/quaternion) : quaternion support for numpy. by  @moble 
* [pyversor](https://github.com/tingelst/pyversor) : port of (python)[https://github.com/wolftype/versor] to python by @tinglest

## Miscellaneous 
 * Chris Doran (@chrisjdoran) has made [arguments](https://web.archive.org/web/20111030110405/http://www.geomerics.com/downloads/agacse_doran_presentation.pdf) at AGACSE for using Haskel as an suitable language for GA. See https://github.com/ga , @lukeburns. an intersting feature which might be realizable in python is the lazy evaluation of objects (perhaps through use generators as return types).   
