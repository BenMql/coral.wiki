* * * 
# Entering equations in Coral.
* * * 
## Overview
* * * 

Equations can be input in the form of a text file, some example of which are found in `${CORAL_ROOT}/etc/coral_equations_examples/` (among them, `coral.equations.RBC_primitiveVars_Vanilla` implements rotating Rayleigh-Bénard convection, in the primitive variables formulations). Here we offer a reference for the structure of these files. The reader is advised to consult tutorials available in the form of jupyter notebooks [in the `${CORAL_ROOT}/doc` repository](https://www.github.com/BenMql/coral/tree/master/doc). More tutorials will be added with time. Alternatively, benchmarks in both this wiki and the [in the `${CORAL_ROOT}/etc/benchmarks` repository](https://www.github.com/BenMql/coral/tree/master/etc/benchmarks) provide starting points for flows under the influence of buoyancy, rotation, and magnetic fields.

* * * 
## Checking the file
* * * 

The file that represents the equations will be read by C routines, and then interpreted by the Fortran program. For this reason, the syntax (described below) is rigid, and relatively unforgiving: a mere missing (or extra!) space will cause the code to crash. When running on a supercomputer, it can be frustrated to have a job spend hours in the queue, only to discover that it crashed because of a typo. For this reason, it is possible to check the equations: first compile a light executable using `make clean checks`, which produces `${CORAL_HOME}/build/coral.checks.x`. You should then copy this executable to the directory containing your run, and execute it in the prompt of a login node: `./coral.checks.x`. If `coral.equations` is inconsistent, an error message will appear. Otherwise, if the file is correct, the execution ends with:
```
...
 =================================================================
  * * * THE EQUATION FILE WAS SUCCESSFULLY READ AND INTERPRETED !! * * *
```


* * * 
## Syntax
* * * 

Information should be entered in a given order, and it is recommended to use comment lines `>>====================<<`, which are ignored by the executable, to keep the file structured, clean, and legible by humans.

All lines start with `>>kindOfInformation` and end with `<<`, where `kindOfInformation` is a tag that designates what information is provided in the current line, e.g. `Param`, or `new_equation`, or `add_rhs_linear`. We indicate thereafter how to enter equations in the correct order. The end of the file has to be marked by the `>>EOF<<` line.

Information should be entered in the `coral.equations` file in the same order as it is presented here. 

* * * 
## Parameters
* * * 
First, we define numerical parameters, in the format:
```
>>Param :: paramName := paramValue <<
```
where `paramName` is a string use to refer to the parameter (`Prandtl`, `iEkman`, `RayleighPr`, etc.), and `paramValue` is a real, double precision number in Fortran syntax (2.5d0, 1.d7, 2.d-6). Remember that numerical prefactors that enter the equations and cannot be absorbed in other numerical parameters have to be defined as well, such that:
```
>>Param :: two := 2.0d0 <<
>>Param :: mThree := -3.0d0 <<
```

Most users are interested in systems forced by linear instability (e.g. Rayleigh-Bénard convection) of by sources that do not depend on geometrical parameters (e.g. the homogeneous forcing in Poiseuille flows). These users can skip what follows and jump to the next section `Linearly coupled variables`. 

Some, however, may be interested in sources that do depend on a geometrical parameter (e.g. the exponential skin depth when modelling radiative heating, see Lepot et al. PNAS 2017, Bouillaut et al. JFM 2019 or Miquel et al. JFM 2020). In these cases, the value of the source parameters must be entered after the tag `>>sourceParam` followed by the hard-coded parameter name (see `coral/src/layer_pencils/LP_user_sources_definitions.f90). For instance:
```
>>sourceParam :: HovEll := 41.6d0 <<
```

* * *
## Linearly coupled variables
* * * 

A subtlety of Coral is the distinction between fluctuations and mean. Fluctuations depend on x,y, and z, and have a zero x,y-mean. Mean fields depend only on z. The reason behind that is that often, mean fields obey equations that significantly differ from the equations governing fluctuations. For instance, in the velocity/pressure formulation of the Navier-Stokes equation, the mean (horizontally averaged) flows obey equations that do not imply pressure. In the velocity potentials formulation, the difference is even more noticeable: fluctuations can be written as a curl and a double curl of potentials governed by a second and a fourth order equation, whereas mean flows obey the standard second order equations. For this reason, it was decided that mean and fluctuations would be *permanently* distinguished, even in cases when this is superfluous.

Names of linearly coupled variables are declared after the `>>linear_variable_kxky` tag for fluctuations, and after the `>>linear_variables_mean` for mean fields. For instance:
``` 
>>linear_variable_kxky :: u <<
>>linear_variable_kxky :: p <<
>>linear_variable_mean :: uMean <<
```

To understand the distinction with what follows, it may be helpful to consider `linear_variable_kxky/mean` as collections of coefficients in spectral space.

* * *
## Creating fields by assembling fluctuations and means
* * * 

To compute quadratic terms, we need fields. For instance, before we compute the product `uv`, we need to compute separately each variable in physical space. Since, for linear algebra reasons, we treat separately spectral coefficients of the means and of fluctuations, we must now define a recipe for merging these coefficients.

Let us call `uFull` the field (think physical space) that contains both the mean and the fluctuations. We can declare this field and enter its definition with:
```
>>linear_variable_full :: uFull <<
>>linear_variable_full_build :: + uMean <<
>>linear_variable_full_build :: + u <<
```

The vertical velocity has zero mean (for incompressible flows), so that its definition looks almost absurd. Still, from a computational point of view, it is necessary to distinguish `wFull`, which refers to the computation of a field in physical space, and `w`, which contains the spectral coefficients of `w` with a non-zero wavenumber:
```
>>linear_variable_full :: wFull <<
>>linear_variable_full_build :: + w <<
```


At this stage, this seems like an unnecessarily convoluted process. To understand its benefits, consider the curl and double curl potential formulation. In this formulation, `uFull` and `vFull` are defined by contributions from a mean flow and both the toroidal and the poloidal potentials:
```
>>linear_variable_full :: uFull <<
>>linear_variable_full_build :: + uMean <<
>>linear_variable_full_build :: - dy.psi <<
>>linear_variable_full_build :: + dx.dz.phi <<
>>linear_variable_full :: vFull <<
>>linear_variable_full_build :: + vMean <<
>>linear_variable_full_build :: + dx.psi <<
>>linear_variable_full_build :: + dy.dz.phi <<
>>linear_variable_full :: wFull <<
>>linear_variable_full_build :: - dx.dx.phi <<
>>linear_variable_full_build :: - dy.dy.phi <<
```
In sum, distinguishing fields in physical space (as building blocks for the nonlinearity) and spectral coefficients allows for flexibility, e.g. it offers the possibility to define solenoidal vector fields (incompressible flows, magnetic fields, etc.) using potentials. 


### Vertical decomposition: barotropic and baroclinic components

It is possible to compute the barotropic (vertically integrated) and the baroclinic (zero vertical mean) components of any variable, thereby defining new variables in their own right. Since [issue #35](../issues/35) This is obtained by adding one the lines
```
>>vertical_decomposition     :: baroclinic <<
>>vertical_decomposition     :: barotropic <<
```
to the `linear_variable_full` definition.

* * *
## Defining quadratic variables
* * * 

The "full" linear variables defined above can be combined into quadratic variables, following the format:
```
>>quadratic_variable :: qVarName := linearVar1.linearVar2 <<
```
where `linearVar1` and `linearVar2` (which can point to the same variable, btw) have been declared as `linear_variable_full`. For example:
```
>>quadratic_variable :: uu := uFull.uFull <<
>>quadratic_variable :: vw := vFull.wFull <<
```
It is also possible to define filtered quadratic variables, from which the vertical average at every position `(x,y)` has been substracted
```
>>zFiltered_quadratic_variable :: uw := uFull.wFull <<
```

* * *
## Interlude: The quasi-Inverse technique
* * *

The keep the condition number of matrices under control (and prevent any loss of accuracy as the number of Chebyshev polynomials increases), we use the quasi-inverse technique. (See, e.g. Zebib, J. Comput. Phys. (1984) or Greengard, SIAM J. Numer. Anal. (1991), or Julien and Watson, J. Comput. Phys. (2009)]. 

The spirit of this approach is merely to eliminate all derivatives with respect to z by consecutive integrations with respect to z. More details (and TeX formulas!) are available [in the `${CORAL_ROOT}/doc/coral_input_0_quasiInverse.ipynb` notebook](https://www.github.com/BenMql/coral/tree/master/doc/coral_input_0_quasiInverse.ipynb). The technique is applied to many different equations [in the `${CORAL_ROOT}/doc` repository](https://www.github.com/BenMql/coral/tree/master/doc)

Rewriting the equations with the quasi-inverse method is preliminary to entering them in coral.

* * *
## Entering equations
* * *
Just as with linear variables, we must distinguish between equations for the mean and the fluctuations. Equations governing fluctuations are declared first. Sets of linearly coupled equations are each announced using 
``` 
>>add_set_of_coupled_kxky_equations <<
```
followed by a list of the linearly coupled vars, with their boundary conditions:
```
>>linearly_coupled_var :: u <<
>>add_BC_for_this_var :: 20 <<
>>linearly_coupled_var :: v <<
>>add_BC_for_this_var :: 20 <<
```
Boundary conditions are entered as integers: 
+ `0` : no boundary condition for this variable
+ `10` : Dirichlet (vanishing) at z=+1
+ `11` : Dirichlet (vanishing) at z=-1
+ `12` : Neuman (vanishing z-derivative) at z=+1
+ `13` : Neuman (vanishing z-derivative) at z=-1
+ `20` : Dirichlet on both sides
+ `21` : Neuman (vanishing z-derivative) on both sides
+ `22` : Top (z=+1) Dirichlet, Bottom (z=-1) Neuman
+ `23` : Top (z=+1) Neuman, Bottom (z=-1) Dirichlet
+ `40` : bound. cond. for `phi` potential: no-slip top and bottom (Dirichlet *and* Neuman on both sides)
+ `41` : bound. cond. for `phi` potential: stress-free top and bottom (Dirichlet *and* vanishing second-order derivative on both sides)
+ `42` : bound. cond. for `phi` potential: no-slip top and stress-free bottom
+ `43` : bound. cond. for `phi` potential: stress-free top and no-slip bottom
+ Chebyshev recombination matrices for implementing arbitrary homogeneous boundary conditions can be added to `coral/src/cheby_tools/chebyshev_galerkin_2.f90`

Next, the equations that belong to the coupled set are entered one after the other. Each equation is preceded by declaring its order in z (here, 2):
```
>>new_equation :: 2 <<
```
Three kinds of contributions can enter the equations: linear terms in the time-derivative; linear terms in the right hand side (rhs); quadratic terms in the rhs. They are respectively prefixed with `>>add_d/dt_term `, `>>add_rhs_linear`, and `>>add_rhs_NL`. Each contribution is a sum of terms, each of which contains : 
+ a sign `+/-`, which *has to* be defined. (There is *no* convention that a missing sign is a plus sign. A missing sign will cause a crash. This is a frequent mistake. Another common source of error is that *this sign has to be surrounded by spaces*)
+ exactly one linear or quadratic variable name
+ the variable can be multiplied by one or more parameters
+ the variable can be differentiated (`dx`, `dy`) or integrated (`Iz`, with an upper-case `I`)
+ single dots '.' in between these parameters/factors/variables to serve as mortar

In addition, the user may include body forces of source terms in the equations with the prefix: `>>add_rhs_source`. This necessitates a bit of (streamlined) hard-coding [which is described on a separate page](./source_terms).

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

