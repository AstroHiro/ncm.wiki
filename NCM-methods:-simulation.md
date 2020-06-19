This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# simulation
Performs NCM-based estimation or control of a given nonlinear dynamical system and generates figures of simulation results on state and tracking error histories.
## Parameters
* dt : float\
simulation time step
* tf : float\
terminal time
* x0 : ndarray - (n, )\
initial state
* dscale : float, optional, default is 10\
scale of external disturbance
* xnames : str, optional, default is "num"\
list containing names of each state, when xnames = "num", they are denoted as xnames = ["state 1","state 2",...]
* Ncol : int, optional, default is 1\
\# columns of state figures to be generated
* FigSize : tuple, optional, default is (20,10)\
size of state figures to be generated
* FontSize : float, optional, default is 20\
font size of figures to be generated

## Returns
* this : ndarray - (int(tf/dt)+1, )\
time history
* xhis : ndarray - (int(tf/dt)+1,n)\
state history