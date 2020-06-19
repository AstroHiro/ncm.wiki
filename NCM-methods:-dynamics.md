This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# dynamics
Computes a vector field of a given nonlinear dynamical system with a state feedback input.
## Parameters
* x : ndarray - (n, )\
current state x
* dEf : function - ndarray (n, ) -> (n, )\
function that returns state feedback input at current state
## Returns
* fout : ndarray - (n, )\
vector field of given nonliner dynamical system with state feedback input