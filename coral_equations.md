
[Back to home](./Home.md)
* * *
* * * 
# Entering equations in Coral.
* * * 
## Overview
* * * 

Equations can be input in the form of a text file, an example of which is `{CORAL_ROOT}/etc/coral_equations_examples/coral.equations.RBC_primitiveVars_Vanilla` which implements rotating Rayleigh-Benard convection, in the primitive variables formulations. Before we dive into modifying this file, the reader should first have a glance at it.

Information should be entered in a given order, and it is recommended to use comment lines `>>====================<<`, which are ignored by the executable, to keep the file structured, clean, and legible by humans.

All lines start with `>>kindOfInformation` and end with `<<`, where `kindOfInformation` is a tag that designates what information is provided in the current line, e.g. `Param`, or `new_equation`, or `add_rhs_linear`. We indicate thereafter how to enter equations in the correct order.

* * * 
## Parameters
* * * 
At the top, we define numerical parameters, in the format:
```
>>Param :: paramName := paramValue <<
```
where paramName is a string use to refer to the parameter (`Prandtl`, `iEkman`, `RayleighPr`, etc.), and paramValue is a real, double precision number in fortran syntax (2.5d0, 1.d7, 2.d-6).

* * *
## Linearly coupled variables
* * * 

Here we introduce a subtlety of coral: we distinguish between fluctuations and mean. Fluctuations depend on x,y, and z, and have a zero x,y-mean. Mean fields depend only on z. The reason behind that is the Navier-Stokes equation. Written in primitive variables, the mean flows obey equations that are significantly different than the finite k modes. (Pressure and the vertical velocity are absent for the mean flows.) Written using velocity potential, the difference is even more noticeable: fluctuations can be written as a curl and a double curl, whereas mean flows are ... well just mean flows. For this reason, it was decided that mean and fluctuations would be *permanently* distinguished.

To create a linearly coupled variable, enter lines in the format:
``` 
>>linear_variable_kxky :: u <<
>>linear_variable_kxky :: p <<
>>linear_variable_mean :: uMean <<
```

* * *
## Assembling the fluctuations and the means
* * * 

We now stitch the mean and fluctuating variables so that to form "full" linear variables. For each full linear variable, we first enter its name, for instance:
```
>>linear_variable_full :: uFull <<
```
Then we build the variables by adding as many mean and/or fluctuating fields as necessary. Using primitive variables, the x velocity would be:
```
>>linear_variable_full_build :: + uMean <<
>>linear_variable_full_build :: + u <<
```
Had we elected to use velocity potentials instead, we would define `uFull` as:
```
>>linear_variable_full_build :: + uMean <<
>>linear_variable_full_build :: - dy.psi <<
>>linear_variable_full_build :: + dx.dz.phi <<
```

* * *
## Defining quadratic variables
* * * 

The "full" linear variables defined above can be combined into quadratic variables. The format is 
```
>>quadratic_variable :: qVarName := linearVar1.linearVar2 <<
```
where `linearVar1` and `linearVar2` (which can point to the same variable, btw), must have been defined as `linear_variable_full` above. For example:
```
>>quadratic_variable :: uu := uFull.uFull <<
>>quadratic_variable :: vw := vFull.wFull <<
```

* * *
## Entering equations
* * *
Soon ...



* * *
## Pitfalls
* * * 

The text file will be read by C routines, and the information will be processed by fortran routines to cast it into derived types. As a whole, this workflow is unforgiving to formatting error. Below is a check list in case of mysterious crashes:

+ all lines end with `<<` preceeded by a space
+ all lines start with `>>infoTag` followed by at least a space
+ when a line contains `::`, these 2 symbols must be preceeded and followed by a space
+ when a line contains `:=`, these 2 symbols must be preceeded and followed by a space
+ when a line contains `:=`, these 2 symbols must be preceeded and followed by a space
+ all terms following `add_d/dt_term`, `add_rhs_linear`, `add_rhs_NL` have signs, surrounded by spaces. Products are figured by a dot (without space)
+ `>>EOF<<` marks the end of the file

* * *
* * * 
[Back to home](./Home.md)
