When running the slab version, the code will terminate if ran with a number of processes that does not allow for an even domain decomposition in both spectral space (`NX/2` slabs) and physical space (`3.NY/2` slabs). The following message will appear: 
```
  ----------------- WRONG PARAMETERS PROVIDED AT RUNTIME ----------------
 Coral slab version: number of processes incompatible with the resolution
 Please run with a number of cores that divides NX/2 *and* 3.NY/2,
 where NX and NY are the values entered in coral.parameters.in
 Terminating now.
  ----------------- WRONG PARAMETERS PROVIDED AT RUNTIME ----------------
```
A handful trick: for slender domains, when possible it is best to define 'Y' as the "shallow" periodic direction (so that the maximum number of processes is larger).