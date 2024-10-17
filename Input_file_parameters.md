[Back to home](./Home)
* * *
* * * 
## Example
Below is an example for the `coral.parameters.in` file. The format should not be modified. (Do not insert lines)
```
0           ! ........... RESOLUTION ............ !
64          ! 01 ! (INT) ... along X         ! 01 !
64          ! 02 ! (INT) ... along Y         ! 02 !
48          ! 03 ! (INT) ... along Z         ! 03 !
0           ! ............ GEOMETRY ............. !
1.0d0       ! 05 ! (DBL) x/z aspect ratio    ! 05 !
1.0d0       ! 06 ! (DBL) y/z aspect ratio    ! 06 !
1.d0        ! 07 ! (DBL) gap (should=1.0_dp) ! 07 !
0.5d0       ! 08 ! (DBL) center              ! 08 !
0           ! .......... TIMESTEPPING ........... !
0.001d0     ! 10 ! (DBL) maximum timestep    ! 10 !
0.3d0       ! 11 ! (DBL) timestep tolerance  ! 11 !
0.2d0       ! 12 ! (DBL) CFL Factor          ! 12 !
'ARS_222'   ! 13 ! scheme                    ! 13 !
0           ! ......... QUICKSAVE RESTART ....... !
.False.     ! 15 ! (BOO) quicksave restart   ! 15 !
0           ! ............ TIMER ................ !
7200.d0     ! 17 ! (DBL) Time limit (in sec.)! 17 !
```

## Explanation

The number of modes is entered as parameters 01,02,03 (*before* dealiasing. In other words, resolutions in physical space are larger by a factor 3/2).

The geometry of the layer is encoded by parameters 05,06,07,08.

Timestepping details are then entered. The time-step will be adjusted at runtime, but cannot exceed the value set by parameter 10. The optimal timestep size is computed using a CFL criterion with the numerical factor entered in parameter 12. Since change the timestep requires refactorizing the matrices, the timestep is changed only if the change is significant. This tolerance is parameter 11. In the example above, if the timestep changes by less than 30%, it is kept constant. Finally, the timestepping scheme can be chosen among `ARS_111` (backward Euler), `ARS_222` (2nd order RK), `ARS_443` (3rd order RK, following Ascher, Ruuth, Spiteri), the accuracy of which are documented [in this benchmark](./benchmark00_heat_equation).

If the CheckPoints of a previous run are copied in the Restart folder, one may elect to restart with this initial condition, for parameter 15 set to .True.
Otherwise, if parameter 15 is .False., the simulation is initialised with small-amplitude noise. 

Finally, parameter 17 is the value (in seconds) after which the code will terminate.
* * *
* * * 
[Back to home](./Home)
