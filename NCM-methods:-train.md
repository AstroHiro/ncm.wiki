This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# train
Trains a neural network to be used for designing an NCM and returns a Keras neural network model.
## Parameters
* iTrain : 1 or 0, optional, default is 1\
IdXTrain = 1 for training NCM and = 0 for using pretrained NCM
* Nbatch : int, optional, default is 32\
batch size of NCM training
* Nlayers : int, optional, default is 3\
\# layers of NCM 
* Nunits : int, optional, default is 100\
\# units of each layers of NCM
* Nepochs : int, optional, default is 10000\
\# training epochs
* ValidationSplit : int, optional, default is 0.1\
proportion of training data used as verification data
* Patience : int, optional, default is 20\
\# epochs with no improvement after which training will be stopped
## Objects to be updated
* model : keras neural net model - ndarray (k,n) -> (k,int(n*(n+1)/2))\
function that returns cholesky-decomposed approximate optimal contraction metrics (i.e. NCMs) for given k states
* When iTrain = 0, follwoing objects will also be updated\
* alp_opt : float
optimal contraction rate
* chi_opt : numpy.float64\
optimal upper bound of condition number of contraction metrics
* nu_opt : numpy.float64\
optimal upper bound of induced 2-norm of contraction metrics
* Jcv_opt : numpy.float64\
optimal steady-state upper bound of tracking error