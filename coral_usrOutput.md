[Back to home](./Home.md)
* * *
* * * 
```
>>Volume :: uu ;; Period= 10000 <<
>>Volume :: uFull ;; Period= 10000 <<
>>ZSlice :: uFull ;; Period= 1000 ;; Position= 32 <<
>>Profile:: tFull ;; Period= 50 <<
>>EOF<<
```
This file contains a list of slices, profiles, and volumes of variables, global quantities. Variables that can be exported that way must have been declared as `linear_full_variable` or `quadratic_variable` in [coral.equations](./coral_equations.md)

For both volumes, slices, and profiles, the period must be entered. As a rule of thumb, I export volumes relatively rarely (period is 10000 timesteps), slices a little more frequently (period 500 timesteps), and profiles even more frequently. 

Profiles are horizontally averaged so that no additional information is necessary.

For slices, the position along the orthogonal direction must be entered. Valid values are in the range 1, 3N/2. If the orthogonal direction is the Z direction (`>>ZSlice`), then the position corresponds to the index on the Gauss-Lobatto grid. (Which we remind the reader, is inverted: 1 is top, 3Nz/2 is bottom.)

As usual, observe the syntax: lines start with `>>tag ::`, end with `<<`. Colons and semi-colons are surrounded with spaces. `Position=` is a block (no space before the equal sign). `>>EOF<<` marks the end of the file.

* * *
* * * 
[Back to home](./Home.md)
