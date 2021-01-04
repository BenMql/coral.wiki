
[Back to home](./Home.md)
* * *
* * * 
```
>>Volume_average :: uu <<
>>Volume_average :: vv <<
>>Volume_average :: ww <<
>>Volume_average :: tw <<
>>Horizontal_avg :: tFull ;; Position= 23 <<
>>Horizontal_avg :: tFull ;; Position= 35 <<
>>EOF<<
```
This file contains a list of global quantities, computed as volumic or horizontal averages and exported at each timestep in a timeseries stored in the `Timeseries` directory. Variables that can be exported that way must have been declared as `linear_full_variable` or `quadratic_variable` in [coral.equations](./coral_equations.md)

In case of horizontal averages, the prefix `zSlice_average` in used. The user must then define the position (on the Gauss Lobatto grid) of the horizontal slice after the keyword `;; Position=` . Valid values range from 1 (top) to 3NZ/2 (bottom). (keep in mind that the gauss grid is inverted)

As usual, observe the syntax: lines start with `>>tag ::`, end with `<<`. Colons and semi-colons are surrounded with spaces. `Position=` is a block (no space before the equal sign). `>>EOF<<` marks the end of the file.

* * *
* * * 
[Back to home](./Home.md)
