## Example

Below is an example for the `coral.usrOutput` file. Add or delete as many lines as necessary, so that to request all the (horizontally-averaged) profiles, slices, and volumes that you may need. Keep the syntax: lines start with `>>kindOfInformation`, end with `<<`. Spaces surround `::` and `;;`. The keyword `Period=` is attached (no space). No empty line. The last line `>>EOF<<` marks the end of the file.

```
>>Volume :: uu ;; Period= 10000 <<
>>Volume :: uFull ;; Period= 10000 <<
>>ZSlice :: uFull ;; Period= 1000 ;; Position= 32 <<
>>Profile:: tFull ;; Period= 50 <<
>>EOF<<
```

## Reference

This file contains a list of slices, profiles, and volumes of variables, global quantities. Variables that can be exported that way must have been declared as `linear_variable_full` or `quadratic_variable` in [coral.equations](./Input_file_equations)

For each object to be exported (i.e. each line in `coral.usrOutput`), the prefix must be one of:

```
>>Volume ::
>>ZSlice ::
>>YSlice ::
>>XSlice ::
>>Zsummed::
>>Profile::
```

For all these objects, a `Period` must be entered. To save memory, Volume may be exported less frequently than slices. (My personal choice is a period about 10000 timesteps for volumes, versus 1000 timesteps for slices.)

`>>Profiles` are implicitly along z, and horizontally averaged (which is why no additional information is necessary).

`>>ZSummed` corresponds to a vertically summed slice of a quantity (as a function of the horizontal coordinates).

For slices, a `Position` along the orthogonal direction must be entered. This parameter is an integer that labels the gridpoint where we slice the data. Valid values are in the range `1:3N/2`. For vertical slices orthogonal to `X` or `Y` (`>>XSlice` and `>>YSlice`) the corresponding grid is the equispaced, Fourier collocation grid. For horizontal slices (`>>ZSlice`), the position corresponds to the index on the [Gauss collocation grid](./7_Chebyshev_grids). (Which we remind the reader, is inverted: `1` is the top, `3NZ/2` is the bottom.) 
* * *
* * * 
[Back to home](./Home)
