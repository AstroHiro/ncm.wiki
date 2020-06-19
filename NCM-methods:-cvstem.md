This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# cvstem
Samples optimal contraction metrics of a given dynamical system in a given state space by the [CV-STEM](https://arxiv.org/abs/2006.04359) method. These metrics will be used for the neural network training in the [train](https://github.com/AstroHiro/ncm/wiki/NCM-methods:-train) method.
## Objects to be updated
* c_over : numpy.float64, to be used for iNCM = "est"\
Approximate upper bound of Cfun(x) in given state space
* b_over : numpy.float64\
Approximate upper bound of Bw(x) in given state space
* g_over : numpy.float64, to be used for iNCM = "est"\
Approximate upper bound of Gw(x) in given state space
* xs_opt : ndarray - (Nx,n), where Nx is # samples to be used for NCM\
randomized state samples
* Ws_opt : list of length Nx\
list containing inverse of ndarray (n,n) optimal contraction metrics
* chi_opt : numpy.float64\
optimal upper bound of condition number of contraction metrics
* nu_opt : numpy.float64\
optimal upper bound of induced 2-norm of contraction metrics
* Jcv_opt : numpy.float64\
optimal steady-state upper bound of estimation or tracking error