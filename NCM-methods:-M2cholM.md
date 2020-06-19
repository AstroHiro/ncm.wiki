This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# M2cholM
Computes cholesky-decomposed optimal contraction metrics obtained by the CV-STEM algorithm.
## Objects to be updated
* Ms_opt : list of length Nx, where Nx is # samples to be used for NCM\
list containing ndarray (n,n) optimal contraction metrics
* cholMs : list of length Nx\
list containing ndarray (int(n*(n+1)/2), ) optimal contraction metrics