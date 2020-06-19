This software is released under the MIT License, Copyright (c) 2020 [Hiroyasu Tsukamoto](https://hirotsukamoto.com/). See [here](https://github.com/AstroHiro/ncm#license) for details.
# rk4
Computes a state at the next time step by the 4th order Runge-Kutta method.
## Parameters
* x : ndarray - (n, )\
current state x
* dEf : function - ndarray (n, ) -> (n, )\
function that returns state feedback input at current state
* fun : function - ndarray (n, ) -> (n, )\
function to be integrated
## Returns
* x : ndarray - (n, )\
state at next time step