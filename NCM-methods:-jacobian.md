This software is released under the MIT License, see [here](https://github.com/AstroHiro/ncm/blob/master/README.md#license) for details.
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