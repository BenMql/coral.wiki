Output for Convective flows in plane layer geometry
===================================================

Overview
--------

The user can choose to output any variable identified by a code (see table [here](https://bitbucket.org/benmql/coral/wiki/output_table)) in many different ways: volume, slices, profiles, and probes. For each object that the user elects to output, a list that contains the relevant information needs to be read by the code. This lists contains the following informations: `[var_code, where_x, where_y, where_z, decimation]` where :

* `var_code` identifies the variable (see table below)
* `where_x`, `where_y` and `where_z` identify fully the object which is output. The convention is the following. When a positive value is given, we output the corresponding collocation grid-point along this direction. When `0` is given, all the grid points along this direction are output. When `-1` is entered, an average along this direction is performed. Hence the number of \verb|0|'s indicates the dimensionnality of the output. For instance, `[0,0,12]` corresponds to an `XY` slice at depth 12 (i.e. the twelfth grid point along :math:`z`); `[0,0,-1]` is a vertically averaged `XY` slice; `[3,0,0]` is a `YZ` slice (meridional slice) taken at the third grid point along x; `[0,5,-1]` is a vertically-averaged `x-`profile at position `y=5`; `[6,4,2]` is a point probe; `[0,0,0]` is a full volume; `[-1,-1,-1]` is volumic average; and so on... Pitfall: We use the Gauss-Chebyshev collocation grid for bounded directions. This grid does *not* contain the endpoints. Therefore one may not obtain the value on the bounding surfaces by setting the `where_#` (with `#` being `x`, `y`, or `z`) value to :math:`1` or `N#`. Rather, along bounded directions, the convention is that the lower (or leftmost) surface corresponds to `where_#=-2`, whereas the upper (or rightmost) surface corresponds to `where_#=-3`.

* Each object is output every `decimation` timesteps. (Caution: timestep size is variable.)


If the user want to output the kinetic energy, the heat flux at the top and bottom plate at every time-step; a full volume of temperature every 1000 time-steps; a azimuthally averaged vertical profile of vertical velocity at latitude `y=10` every 10 time-steps; a meridional slice of vertical velocity at longitude `x=3` every 50 time-steps; he would enter the following lists:

`[202,-1,-1,-1,1]`
`[201,-1,-1,-3,1]`
`[4,0,0,0,1000]`
`[3,-1,10,0,10]`
`[3,3,0,0,50]`

* * *
* * * 
[Back to home](https://bitbucket.org/benmql/coral/wiki/Home)