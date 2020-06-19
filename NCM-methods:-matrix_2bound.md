This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# matrix_2bound
Computes an approximate upper bound of the induced 2-norm of a given matrix function in a given state space.
## Parameters
* fun : function - ndarray (n, ) -> (n1,n2)\
given matrix function
## Returns
* mat_over_out : numpy.float64\
upper bound of induced 2-norm of given matrix function in given state space