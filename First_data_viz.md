[Back to home](./Home.md)                                             
* * *
* * * 

# Timeseries

* * *

After your first run, the `Timeseries` subdirectory should contain a few files, depending on how you set up the `coral.timeseries` file:
```
$ ls Timeseries/
tFull_XYavg_z00023.dat  tFull_XYavg_z00035.dat  time.dat  tw_volAvg.dat  uu_volAvg.dat  vv_volAvg.dat  ww_volAvg.dat
```

For plotting a family of volume-averaged timeseries, run the `plot_volAvg_timeseries.py` python routine with a list of variable as suffix. For instance, for timeseries of kinetic energy along each axis, type:
```
python plot_volAvg_timeseries.py uu vv ww
```

For horizontally-averaged quantities, run the `plot_xyAvg_timeseries.py` python routine, with a list of pairs of names and indices for z. For instance, for plotting the full temperature field at index 23 and 35, enter:
```
python plot_xyAvg_timeseries.py tFull 23 tFull 35
```

Upon examination of these files, you will soon realize that plotting the timeseries contained in the file `my_var.dat` as a function of time can be as simple as:
```
import numpy as np
import matplotlib.pyplot as plt

time  = np.fromfile('time.dat',   dtype=np.float_)
myVar = np.fromfile('my_var.dat', dtype=np.float_)
plt.plot(time, myVar)
plt.show()
```
* * * 

# Volumes

* * *
*brief doc. Full ref will be uploaded later*

A python class for loading (and processing) volumes exists in `process_data.py`. I recommand getting familiar with this class in an interactive python session (I like ipython; Jupyter is also very popular). Once you're familiar with the functionalities, use them in your own python scripts.

Start by load the class:
```
from process_data import plane_layer_volume
```
Load some volumes into the class instance `a`:
```
a = plane_layer_volume( list_var_str=['linear_var01', 'quadra_var02', linear_var02'], time_int=200)
```
The class contains a look-up table of the volume it contains: `a.lut` returns a list of strings. 

The corresponding volumes are stored in rank-3 numpy arrays stored in `a.dat[i]` where `i` is an index.

Volumes can be differentiated by calling `.xdiff`, `.ydiff` or `zdiff` methods, and providing their index. For differentiating w.r.t. z `quadra_var02`, located at index 1 according to the look-up table (recall that python is 0-based indexing...)enter:
``` 
a.zdiff(1)
```
You can now check in `a.lut` that a new volume has been created. This volume can be manipulated exactly like the others. In particular, we can differentiate it (again), say w.r.t. x:
```
a.xdiff(3)
```
which creates a new volume indexed in `a.lut`, etc.

Volumes can be horizontally averaged using `.horizontally_average(index)`. This appends a profile (i.e. a rank-1 array that depends on z only) to the list `a.profile`. This list is referenced by a separate look-up table: `a.lut_profiles`.

Display a slice of a given volume with `.plot_slice`. This method takes as argument the index iVol of the volume and the index iz on the Gauss Lobatto grid where the slice should be taken:
```
a.plot_slice(varInt= iVol, z= iz)
```



* * * 

# Slices

* * *

For the time being, helpful routines are missing. They will be uploaded soon. To write you own visualisation routines, you merely need to know that data is stored unformatted, in an order such that z is the fastest index, y is intermedite, and x is slowest. Thus, data can be read in numpy array with commands of the form (e.g. for a z-Slice):
```
a = np.fromfile('./Slices/varName_z00014_time00000200_full.dat', dtype=np.float_).reshape(NXAA, NYAA)
```
where NXAA and NYAA are grid sizes (3/2 larger than the number of modes).

* * *
* * * 
Back to home](https://bitbucket.org/benmql/coral/wiki/Home)
