Welcome to our NCM python package for real-time robust nonlinear estimation and control via convex optimization. This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/) (see [here](https://github.com/AstroHiro/ncm#license) for details). Here is a brief summary of what you can achieve with this repository.
### NCM class automatically computes
* optimal, provably-stable, robust, and real-time state estimation and control policies of a given nonlinear dynamical system
* [Neural Contraction Metrics (NCMs)](https://arxiv.org/abs/2006.04361)
### Given the following parameters
* nonlinear dynamical system : f of dx/dt = f(x)+g(x)u
* measurement equation (for state estimation) : h of y = h(x)
* actuation matrix (for feedback control) : g of dx/dt = f(x)+g(x)u
* state space of your interest
