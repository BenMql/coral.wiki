[Back to home](./Home.md)
* * *
* * * 

Let's do a follow up of `test_1`. 

Go back to `${PROJECTS}`, edit the `prepare_directory.sh` script so that it will create a directory named `test_2` and source it:
```
source ./prepare_directory.sh
```
If we want to continue `test_1`, we may use the same parameters (perhaps with one or two exceptions):
```
cp ../test_1/*in .
```
Let us copy in our current `Restart` folder the quicksaves that will be used as initial conditions:
```
cp ../test_1/CheckPoints/* Restart/.
```
Finally, let us `coral.parameters.in` so that to restart from a quicksave: parameter 15 should be `.True.`. For the time being, resolution must be kept identical. (This will change soon, so that the user may change the resolution: the fields will be truncated or padded accordingly.)

Now use the same `mpiexec` command as before and the simulation should restart successfully.

* * *
* * * 
[Back to home](./Home.md)
