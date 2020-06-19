## What are [Neural Contraction Metrics (NCMs)](https://arxiv.org/abs/2006.04361)?
This repository contains the [NCM class](https://github.com/AstroHiro/ncm/wiki/Documentation) file which automatically constructs an NCM of a given nonlinear dynamical system, and [Jupyter Notebook](https://jupyter.readthedocs.io/en/latest/install.html) examples for [estimation](https://github.com/AstroHiro/ncm/blob/master/NCMestimation.ipynb) and [control](https://github.com/AstroHiro/ncm/blob/master/NCMcontrol.ipynb) of perturbed nonlinear dynamical systems using an NCM introduced in [this paper](https://arxiv.org/abs/2006.04361). Here are some important facts about the NCM.
1. The NCM is a global neural network-based approximation of an optimal contraction metric.
2. The existence of a contraction metric is a necessary and sufficient condition for exponential stability of nonlinear systems. 
3. The optimality of NCMs stems from the fact that the contraction metrics sampled offline are the solutions of a convex optimization problem (see [CV-STEM](https://arxiv.org/abs/2006.04359) for more details) to minimize an upper bound of the steady-state Euclidean distance between perturbed and unperturbed system trajectories.
4. Due to the differential formulation of contraction analysis, there exists a nonlinear version of estimation and control duality, analogous to the one of the Kalman filter and LQR duality in linear systems (see the [NCM paper](https://arxiv.org/abs/2006.04361) for more).
5. Note that the NCM class file assumes input affine autonomous nonlinear systems, but you can always convert input non-affine non-autonomous systems into an input affine autonomous form by treating t as a state variable and du/dt as a control input.

## Files
* [NCMestimation.ipynb](https://github.com/AstroHiro/ncm/blob/master/NCMestimation.ipynb) : Jupyter Notebook that illustrates how to use classncm.py for nonlinear optimal state estimation
* [NCMcontrol.ipynb](https://github.com/AstroHiro/ncm/blob/master/NCMcontrol.ipynb) : Jupyter Notebook that illustrates how to use classncm.py for nonlinear optimal feedback control
* [classncm.py](https://github.com/AstroHiro/ncm/blob/master/classncm.py) : class file that contains functions required for constructing an NCM of a given nonlinear dynamical system
## Quick guide to [NCMestimation.ipynb](https://github.com/AstroHiro/ncm/blob/master/NCMestimation.ipynb) and [NCMcontrol.ipynb](https://github.com/AstroHiro/ncm/blob/master/NCMcontrol.ipynb)
### Required software
In addition to standard python packages like numpy, you need several other packages and software. The NCM class file [classncm.py](https://github.com/AstroHiro/ncm/blob/master/classncm.py) has been verified to work with CVXPY 1.1.1, Mosek 9.2.11, TensorFlow 2.2.0, and Keras 2.3.1.
* [Jupyter Notebook](https://jupyter.readthedocs.io/en/latest/install.html) to see and edit codes
* [CVXPY](https://www.cvxpy.org/install/index.html) and [Mosek](https://docs.mosek.com/9.2/install/installation.html) to solve convex optimization problems
* [Keras](https://keras.io/about/) and [TensorFlow](https://www.tensorflow.org/install) to construct neural networks (Keras comes packaged with TensorFlow 2.0 as tensorflow.keras)
### List of things you need at least
* nonlinear dynamical system : f of dx/dt = f(x)+g(x)u
* measurement equation (for state estimation) : h of y = h(x)
* actuation matrix (for feedback control) : g of dx/dt = f(x)+g(x)u
* your guess of contraction rate : just put a small number if not sure