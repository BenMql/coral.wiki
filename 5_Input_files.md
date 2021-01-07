[Back to home](./Home)
* * *
* * * 

## List of input files
* * * 

+ [coral.equations](./Input_file_equations) defines the set of PDEs that are going to be time-stepped. Incidentally, it defines the name of variables, which we need for the output routines below. By default, a file corresponding to rotating Rayleigh-Benard equations is imported: `$CORAL_ROOT/etc/coral_equations_examples/coral.equations.RBC_primitiveVars_Vanilla`.
+ [coral.parameters.in](./Input_file_parameters) defines some general parameters: resolution, time-stepper, CFL, timer before shutting down, initial conditions, etc.
+ [coral.timeseries](./Input_file_timeseries) contains a list of variables we want output as timeseries
+ [coral.usrOutput](./Input_file_usrOutput) contains a list of profiles, slices, and volumes of variables we want exported to the disk as the simulation marches forward.

* * *
* * * 
Back to home](./Home)
