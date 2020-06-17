This software is released under the MIT License, see [here](https://github.com/AstroHiro/ncm/blob/master/README.md#license) for details.

Copyright (c) 2020 Hiroyasu Tsukamoto

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
# NCM Class (classncm.py)
This class provides several objects and methods for designing an NCM of a given nonliner dynamical system both for state estimation and feedback control. See the [NCM](https://arxiv.org/abs/2006.04361) and the [CV-STEM](https://arxiv.org/abs/2006.04359) pepers for more details.
## Methods in NCM class
* [ncm](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-ncm) : Computes a Neural Contraction Metric (NCM) M(x) at a current state x.
* [train](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-train) : Trains a neural network to be used for designing an NCM and returns a Keras neural network model.
* [cvstem](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-cvstem) : Samples optimal contraction metrics of a given dynamical system in a given state space by the CV-STEM method. These metrics will be used for the neural network training in the train method.
* [linesearch](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-linesearch) : Finds the optimal contraction rate by line search.
* [cvstem0](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-cvstem0) : Runs one single instance of the CV-STEM algorithm for some given states xs and a given contraction rate alp.
* [M2cholM](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-M2cholM) : Computes cholesky-decomposed optimal contraction metrics obtained by the CV-STEM algorithm.
* [cholM2M](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-cholM2M) : Converts cholesky-decomposed optimal contraction metrics to original form of n by n matrix.
* [jacobian](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-jacobian) : Compute the Jacobian of a given vector field.
* [matrix_2bound](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-matrix_2bound) : Computes an approximate upper bound of the induced 2-norm of a given matrix function in a given state space.
* [dynamics](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-dynamics) : Computes a vector field of a given nonlinear dynamical system with a state feedback input.
* [rk4](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-rk4) : Computes a state at the next time step by the 4th order Runge-Kutta method.
* [unifrand2](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-unifrand2) : Generates a nk-dimensional random point uniformally distributed in a L2-ball of radius d_over.
* [simulation](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-simulation) : Performs NCM-based estimation or control of a given nonlinear dynamical system and generates figures of simulation results on state and tracking error histories.
## Parameters in NCM class (n: state dimension and m: measurement or control input dimension)
* dt : float\
discrete sampling period of CV-STEM
* dynamicsf : function - ndarray (n, ) -> (n, )\
vector field of given dynamical system (i.e. f of dx/dt = f(x) or dx/dt = f(x)+g(x)u)
* h_or_g : function - ndarray (n, ) -> (m, ) for h, (n, ) -> (n,m) for g\
measurement equation h or actuation matrix g (i.e. h of y = h(x) or g of dx/dt  = f(x)+g(x)u)
* xlims : ndarray - (2,n)\
lower and upper buonds of eash state (i.e. xlims[0,:]: lower bounds, xlims[1,:]: upper bounds)
* alims : ndarray - (2, )\
lower and upper bound of contraction rate alpha (i.e. alims[0]: lower bound, alims[0]: upper bound)
* iNCM : str\
iNCM = "est" for estimation and = "con" for control
* fname : str\
file name of your choice for storing NCM models and parameters
* d1_over : float, optional, default is 0.1\
upper bound of process noise (i.e. d1_over or d_over in the NCM paper)
* d2_over : float, optional, default is 0.1\
upper bound of measurement noise or penalty on feedback gains (i.e. d2_over or lambda in in the NCM paper)
* da : float, optional, default is 0.1\
step size of contraction rate alpha for line search in CV-STEM
* Nx : int, optional, default is 1000\
\# samples of CV-STEM to be used for NCM training 
* Nls : int, optional, default is 100\
\# samples to be used for line search in CV-STEM

## Any other objects to be updated in NCM class.
* n : int\
state dimension
* m : int\
measurement or control input dimension
* Afun : function - ndarray (n, ) -> (n,n)\
Jacobian of dynamicsf (can be set to state-dependent coefficient matrix A s.t. f(x) = A(x)x, see the CV-STEM paper for details)
* Cfun : function - ndarray (n, ) -> (n,m), to be used for iNCM = "est"\
Jacobian of measurement equation h (can be set to C s.t. h(x) = C(x)x, see the CV-STEM paper for details)
* Bw : function - ndarray (n, ) -> (n,k1)\
B(x) given in equation (9) or B_2(x) in equation (17) of the NCM paper (B(x) = I and B_2(x) = g(x) are used by default, where g(x) is actuation matrix)
* Gw : function - ndarray (n, ) -> (m,k2), to be used for iNCM = "est"\
G(x) given in equation (9) of the NCM paper (G(x) = I is used by default)
* c_over : numpy.float64, to be used for iNCM = "est"\
approximate upper bound of Cfun(x) in given state space
* b_over : numpy.float64\
approximate upper bound of Bw(x) in given state space
* g_over : numpy.float64, to be used for iNCM = "est"\
approximate upper bound of Gw(x) in given state space
* model : keras neural net model - ndarray (k,n) -> (k,int(n*(n+1)/2))\
function that returns cholesky-decomposed approximate optimal contraction metrics (i.e. NCMs) for given k states
* alp_opt : float\
optimal contraction rate
* chi_opt : numpy.float64\
optimal upper bound of condition number of contraction metrics
* nu_opt : numpy.float64\
optimal upper bound of induced 2-norm of contraction metrics
* Jcv_opt : numpy.float64\
optimal steady-state upper bound of estimation or tracking error
* xs_opt : ndarray - (Nx,n)\
randomized state samples
* Ws_opt : list of length Nx\
list containing inverse of ndarray (n,n) optimal contraction metrics sampled by CV-STEM
* Ms_opt : list of length Nx\
list containing ndarray (n,n) optimal contraction metrics sampled by CV-STEM
* cholMs : list of length Nx\
list containing ndarray (int(n*(n+1)/2), ) optimal contraction metrics sampled by CV-STEM
* Ws : list of length Ncv\
list containing inverse of n by n optimal contraction metrics in current instance of CV-STEM
* chi : numpy.float64\
optimal upper bound of condition number of contraction metrics in current instance of CV-STEM
* nu : numpy.float64\
optimal upper bound of induced 2-norm of contraction metrics in current instance of CV-STEM
* Jcv : numpy.float64\
optimal steady-state upper bound of estimation or tracking error in current instance of CV-STEM
* cvx_status : str\
 problem status of CV-STEM, "optimal", "infeasible", "unbounded", "infeasible_inaccurate", or "unbounded_inaccurate"
* epsilon : float, default is 0.0\
non-negative constant introduced to relax stability condition
* dt_rk : float, default is 0.001\
time step of numerical integration 
