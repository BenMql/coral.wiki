## Source terms and body forces

### Hard-coded definitions

Source terms are user-defined functions of z. 
From a practical viewpoint, they can either represent some volumic forces, or they can be used to impose profiles (velocity, temperature, etc.).

As many source terms as necessary can be defined in `coral/src/layer_pencils/LP_user_sources_definitions.f90`. After modification of this file, the executable needs to be recompiled. Below is an example for this file:

```f90
   ! >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
   ! USER INPUT : HOW MANY SOURCES DO WE NEED?
   ! -----------------------------------------
   self%numberOf_sources = 3
   ! -----------------------------------------
   ! /////////////////////////////////////////
   
   call self%allocate_sources() ! do not modify or displace
   
   ! >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
   ! USER INPUT : SOURCES DEFINITIONS            
   ! -----------------------------------------
   ! source term exponentially decaying from the bottom 
   ! -----------------------------------------
   sourceDef = self%sourceParams('HovEll') * exp(-z * self%sourceParams('HovEll') ) / &
                (1._dp - exp(-self%sourceParams('HovEll') ) )
   call self%add_source( definition = sourceDef,&
                         sourceIndex = 1)   ! this corresponds to source01
   ! -----------------------------------------
   ! uniform sink
   ! -----------------------------------------
   sourceDef = -1._dp 
   call self%add_source( definition = sourceDef,&
                         sourceIndex = 2)   ! this corresponds to source02
   ! -----------------------------------------
   ! hyperbolic tangent source (e.g., some shear)
   ! -----------------------------------------
   sourceDef = tanh((0.5_dp-z) / self%sourceParams('shearL'))
   call self%add_source( definition = sourceDef,&
                         sourceIndex = 3)   ! this corresponds to source03
```
In the example above, we defined three functions: an exponential decay from the bottom (normalized to one on `z=[0,1]`); a constant sink term; a hyperbolic tangent profile. After compilation, they can be included in `coral.equations` as `source01`, `source02`, and `source03`, respectively. 

Note that the definitions of `source01` and `source03` include a numerical parameter each. This means that, at runtime, if `source01` or `source03` are present in the `coral.equations` files, the code also expects to find the value of the related parameter. The parameter names, here `HovEll` and `shearL`, can be any string of 6 letters. It is recommended to use meaningful strings to keep the `coral.equations` file legible. 

While editing this file, keep in mind the following check-list:
+ `self%numberOf_sources` must be set to the number of definition provided in the rest of the file
+ For each source, `sourceDef` may be edited. Each definition must follow modern fortran syntax. Double precision floats are suffixed with `_dp`. `z` is the collocation grid. Common mathematical functions (`exp`, `cos`, `sin`, `tan`, `tanh`, `sqrt`, etc.) are available.
+ A parameter named `paramN` can be included using `self%sourceParams('paramN')`
+ Below each `sourceDef`, one must `call self%add_source` with the integer argument `sourceIndex` being incremented for each source.
+ After edition, check that the last `sourceIndex` at the bottom of the file must match `self%numberOf_sources` at the top. 

 
### Runtime syntax, in `coral.equations`

If you call sources which have numerical parameters, you need to define their numerical value between the last `>>Param` and the first `>>linear_variable_kxky`, e.g. :
```
>>sourceParam :: HovEll := 0.2d0 <<
>>sourceParam :: shearL := 0.125d0 <<
```
This value has to be positive. If needed, a minus sign can be added in the definition of the source, or when calling the source, as we discuss now.

Sources can then be added to the right hand side of an equation with the prefix `>>add_rhs_source`. One can integrate them, or multiply them by parameters, e.g.:
```
>>Param :: heatFlux = 1.d9 <<
>>================================<<
>>sourceParam :: HovEll := 0.2d0 <<
>>================================<<
>>add_rhs_source :: + Iz.Iz.heatFlux.source01 <<
``` 
When using a source alone (without integration, nor numerical prefactor), [this bug](https://github.com/BenMql/coral/issues/27) forces the user to define a parameter equal to one:

```
>>Param :: one = 1.d0 <<
>>================================<<
>>sourceParam :: shearL := 0.125d0 <<
>>================================<<
>>add_rhs_source :: + one.source03 <<
``` 

### Practical example: imposed shear profile

Below we show how to modify [benchmark01](https://github.com/BenMql/coral/tree/master/etc/benchmarks/01_Rayleigh_Benard_stressFree) so that to enforce a stationary mean flow along `x`, in absence of rotation (`iEkman := 0.d0`). 
```
>>Param :: Prandtl := 1.d0 <<
>>Param :: Rayleigh := 2.81d5 <<   
>>Param :: iEkman := 0.d0 <<     
>>Param :: meanFlowAmp := 20.d0 <<
>>====================================<<
>>sourceParam :: shearL := 0.125d0 <<
>>====================================<<
>>linear_variable_kxky :: u <<
[...] 
>>====================================<<
>>add_set_of_coupled_zero_equations <<
>>linearly_coupled_var :: uMean <<
>>add_BC_for_this_var :: 0 <<
>>new_equation :: 0 <<
>>add_rhs_linear :: - uMean <<
>>add_rhs_source :: + meanFlowAmp.source03 <<
>>====================================<<
>>add_set_of_coupled_zero_equations <<
>>linearly_coupled_var :: vMean <<
>>add_BC_for_this_var :: 20 <<
>>new_equation :: 2 <<
>>add_d/dt_term  :: + Iz.Iz.vMean <<
>>add_rhs_linear :: + Prandtl.vMean <<
>>add_rhs_NL     :: - Iz.vw <<
>>====================================<<
[...]
>>EOF<<
```

Explanations: in absence of rotation, the mean horizontal flows `uMean` and `vMean` are no longer coupled. Since `uMean` is imposed by the definition of `source03`, we no longer need boundary conditions:
```>>add_BC_for_this_var :: 0 <<``` 
Furthermore, `uMean` obey an equation which has no derivatives in z:
```
>>new_equation :: 0 <<
```
Finally, we enforce `uMean = source03` with the diagnostic equation:
```
>>add_rhs_linear :: - uMean <<
>>add_rhs_source :: + one.source03 <<
```

### Another example: imposed temperature profile

Similarly, one may impose a stationary temperature profile in rotating convection (see benchmark02):
```
>>Param :: Prandtl := 1.d0 <<
>>Param :: Rayleigh := 2.81d5 <<   
>>Param :: iEkman := 1.d3 <<     
>>Param :: one := 1.0d0 <<
>>====================================<<
>>sourceParam :: shearL := 0.125d0 <<
>>====================================<<
[...] 
>>====================================<<
>>add_set_of_coupled_zero_equations <<
>>linearly_coupled_var :: tMean <<
>>add_BC_for_this_var :: 0 <<
>>new_equation :: 0 <<
>>add_rhs_linear :: - tMean <<
>>add_rhs_NL     :: + one.source03 <<
>>====================================<<
```