## Overview
Coral can output timeseries, by which we mean scalar values computed at each time-step based on any variable of the problem that is computed in physical space. For the time being, two types of timeseries are available: `Volume_average` and `Horizontal_avg`.

`Volume_average` is shorthand notation (and perhaps a bit of a misnomer) for "horizontal average and vertical sum". Based on the field $f(x,y,z,t)$, it returns the function of time defined as:

$$\frac{1}{L_xL_y}\int_0^{L_x}\mathrm{d}x\int_0^{L_y}\mathrm{d}y\int_0^{L_z}\mathrm{d}zf(x,y,z,t)$$

In particular, note the absence of the normalizing factor $(1/L_z)$.

`Horizontal_avg` is shorthand notation for "horizontal average". Based on the field $f(x,y,z,t)$, it returns the function of time defined as:

$$\frac{1}{L_xL_y}\int_0^{L_x}\mathrm{d}x\int_0^{L_y}\mathrm{d}y\mathrm{d}z f(x,y,h,t) $$

The vertical position $h$ at which the horizontal average is computed is defined by adding the keyword `Position`, as we explain below. It is worth noting that this position labelled by an integer that represent its position on a [Chebyshev collocation grid](https://github.com/BenMql/coral/wiki/7_Chebyshev_grids) (a recommended read for the user). We quickly recall the reader that this grid is inverted: `1` is always the highest grid point (top of the computational domain); for the [Gauss-Chebyshev grid (the default option), taking dealiasing into account,](https://github.com/BenMql/coral/wiki/7_Chebyshev_grids#the-gauss--chebyshev-grid-or-inner-points-grid) the bottom of the domain is `3 NZ / 2`. 

 
## Example
Below is an example for the `coral.timeseries` file. Add or delete as many lines as necessary, so that to request all the volume- or horizontally-averaged diagnostics that you may need. Keep the syntax: lines start with `>>kindOfInformation`, end with `<<`. Spaces surround `::` and `;;`. The keyword `Position=` is attached (no space). No empty line. The last line `>>EOF<<` marks the end of the file.


```
>>Volume_average :: uu <<
>>Volume_average :: vv <<
>>Volume_average :: ww <<
>>Volume_average :: tw <<
>>Horizontal_avg :: tFull ;; Position= 23 <<
>>Horizontal_avg :: tFull ;; Position= 35 <<
>>EOF<<
```

## Explanations

This file contains a list of fields in the physical space, computed as volumic or horizontal averages and exported at each timestep in a timeseries stored in the `Timeseries` directory. Variables that can be exported that way must have been declared as `linear_variable_full` or `quadratic_variable` in [coral.equations](./Input_file_equations)

In case of horizontal averages, the `kindOfInformation` prefix is `Horizontal_avg`. The user must then define the position (on the Gauss Chebyshev grid) of the horizontal slice after the keyword `;; Position=` . Valid values range from 1 (top) to 3NZ/2 (bottom). (keep in mind that the Gauss grid is inverted)

### Nota Bene: How to display properly the kinetic energy

Coral displays some information at runtime for every time step. This information is formatted as follows: time step integer, elapsed wall clock time, time step size, and finally root-mean square of the velocity. Please note that the number after `U(rms)` will indeed correspond to the root mean square value of the velocity if the first three lines of the file `coral.timeseries` are either:
```
>>Volume_average :: uu <<
>>Volume_average :: vv <<
>>Volume_average :: ww <<
```
or possibly a permutation of those. 

* * *
* * * 
[Back to home](./Home)
