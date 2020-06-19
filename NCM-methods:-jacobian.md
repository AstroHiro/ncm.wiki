This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# jacobian
Compute the Jacobian of a given vector field.
## Parameters
* x : ndarray - (n, )\
current state x
* fun : function - ndarray (n, ) -> (nout, )\
given vector field
## Returns
* dfdx : ndarray - (ny,n)\
Jacobian of given vector field