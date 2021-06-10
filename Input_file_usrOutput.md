## Example

Below is an example for the `coral.usrOutput` file. Add or delete as many lines as necessary, so that to request all the (horizontally-averaged) profiles, slices, and volumes that you may need. Keep the syntax: lines start with `>>kindOfInformation`, end with `<<`. Spaces surround `::` and `;;`. The keyword `Period=` is attached (no space). No empty line. The last line `>>EOF<<` marks the end of the file.

```
>>Volume :: uu ;; Period= 10000 <<
>>Volume :: uFull ;; Period= 10000 <<
>>ZSlice :: uFull ;; Period= 1000 ;; Position= 32 <<
>>Profile:: tFull ;; Period= 50 <<
>>EOF<<
```

## Explanations

This file contains a list of slices, profiles, and volumes of variables, global quantities. Variables that can be exported that way must have been declared as `linear_variable_full` or `quadratic_variable` in [coral.equations](./Input_file_equations)

For both volumes, slices, and profiles, the period must be entered. As a rule of thumb, I export volumes relatively rarely (period is 10000 timesteps), slices a little more frequently (period 500 timesteps), and profiles even more frequently. 

Profiles are implicitly along z, and horizontally averaged (which is why no additional information is necessary).

For slices, the position along the orthogonal direction must be entered. Valid values are in the range 1, 3N/2. If the orthogonal direction is the Z direction (`>>ZSlice`), then the position corresponds to the index on the Gauss-Chebyshev grid. (Which we remind the reader, is inverted: 1 is top, 3Nz/2 is bottom.) Vertical slices `>>XSlice` and `>>YSlice` are also available.

* * *
* * * 
[Back to home](./Home)
