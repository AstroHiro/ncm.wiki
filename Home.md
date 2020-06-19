Welcome to our NCM python package for real-time robust nonlinear estimation and control via convex optimization. This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/) (see [here](https://github.com/AstroHiro/ncm#license) for details). Here is a brief summary of what you can achieve with this repository.
## NCM class automatically computes
* optimal, provably-stable, robust, and real-time state estimation and control policies of a given nonlinear dynamical system
* [Neural Contraction Metrics (NCMs)](https://arxiv.org/abs/2006.04361)
## Given the following parameters
* nonlinear dynamical system : f of dx/dt = f(x)+g(x)u
* measurement equation (for state estimation) : h of y = h(x)
* actuation matrix (for feedback control) : g of dx/dt = f(x)+g(x)u
* state space of your interest
# What are [Neural Contraction Metrics (NCMs)](https://arxiv.org/abs/2006.04361)?
This repository contains the [NCM class](https://github.com/AstroHiro/ncm/wiki/Documentation) file which automatically constructs an NCM of a given nonlinear dynamical system, and [Jupyter Notebook](https://jupyter.readthedocs.io/en/latest/install.html) examples for [estimation](https://github.com/AstroHiro/ncm/blob/master/NCMestimation.ipynb) and [control](https://github.com/AstroHiro/ncm/blob/master/NCMcontrol.ipynb) of perturbed nonlinear dynamical systems using an NCM introduced in [this paper](https://arxiv.org/abs/2006.04361). Here are some important facts about the NCM.
1. The NCM is a global neural network-based approximation of an optimal contraction metric.
2. The existence of a contraction metric is a necessary and sufficient condition for exponential stability of nonlinear systems. 
3. The optimality of NCMs stems from the fact that the contraction metrics sampled offline are the solutions of a convex optimization problem (see [CV-STEM](https://arxiv.org/abs/2006.04359) for more details) to minimize an upper bound of the steady-state Euclidean distance between perturbed and unperturbed system trajectories.
4. Due to the differential formulation of contraction analysis, there exists a nonlinear version of estimation and control duality, analogous to the one of the Kalman filter and LQR duality in linear systems (see the [NCM paper](https://arxiv.org/abs/2006.04361) for more).
5. Note that the NCM class file assumes input affine autonomous nonlinear systems, but you can always convert input non-affine non-autonomous systems into an input affine autonomous form by treating t as a state variable and du/dt as a control input.