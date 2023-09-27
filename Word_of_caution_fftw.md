[Back to home](./Home)
* * *
* * * 
## Dependency: Use FFTW. Do not substitute with MKL's FFT.

Coral requires to be linked to `fftw3` (pencil version) or `fftw3-mpi` (slab version). Intel's MKL FFTW should not be used. Indeed, although  MKL does provide wrappers to FFTW's interface, some of these wrappers are just empty shells (in particular, the planner for `many real-to-real` cosine transforms is empty.). Thus it is important to link the code to FFTW3, and not to swap the linking order for compilation.

In addition, the pencil version of Coral is linked against a patched version of `2decomp`. The patch requires that `2decomp` uses the `fftw3_f03` interface. 

Bottom line: use `fftw3` for both coral and `2decomp`, keep MKL for linear algebra.

* * *
* * * 
[Back to home](./Home)
