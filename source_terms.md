## Source terms and body forces

Source terms are user-defined functions of z.

As many source terms as necessary can be defined in `coral/src/layer_pencils/LP_user_sources_definitions.f90`. After modification of this file, the executable needs to be recompiled.

```fortran

   ! >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
   ! USER INPUT : HOW MANY SOURCES DO WE NEED?
   ! -----------------------------------------
   self%numberOf_sources = 5
   ! -----------------------------------------
   ! /////////////////////////////////////////
   
   call self%allocate_sources() ! do not modify or displace
   
   ! >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
   ! USER INPUT : SOURCES DEFINITIONS            
   ! -----------------------------------------
   ! Heating localised at the bottom 
   ! -----------------------------------------
   sourceDef = self%sourceParams('HovEll') * exp(-z * self%sourceParams('HovEll') ) / &
                (1._dp - exp(-self%sourceParams('HovEll') ) ) - 1._dp
   call self%add_source( definition = sourceDef,&
                         sourceIndex = 1)   ! this corresponds to source01
   ! -----------------------------------------
   ! Homogeneous cooling (more concise...)
   ! -----------------------------------------
   sourceDef = -1._dp 
   call self%add_source( definition = sourceDef,&
                         sourceIndex = 2)   ! this corresponds to source02
   ! -----------------------------------------
   ! shear localised at the top U(z)
   ! -----------------------------------------
   sourceDef = exp(-(1._dp-z) / self%sourceParams('shearL'))
   !sourceDef = z
   call self%add_source( definition = sourceDef,&
                         sourceIndex = 3)   ! this corresponds to source03
```


```
>>add_rhs_source :: + Iz.Iz.source01 <<
```
The user can modify `coral/src/layer_pencils/LP_user_sources_definitions.f90` to include more sources forms. 

Repeat until all the equations in a given coupled system are defined; then repeat until all the coupled systems are defined. (Sometimes, all variables are linearly coupled and only one coupled system is needed. When possible, it's best from a performance standpoint to break the problem into numerous independant sets of linearly coupled equations.); then repeat with mean equations, the only difference being the declaration `>>add_set_of_coupled_zero_equations <<` (Observe that in the Rayleigh-Benard example, mean velocity and mean temperature are linearly decoupled and defined as such.)