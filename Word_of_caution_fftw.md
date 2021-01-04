[Back to home](./Home)
* * *
* * * 
## Dependency: The FFT library choice. Using Intel MKL's FFT instead of FFTW...

... is a bad idea. 
Long version: both the Coral and `2decomp` compute transforms and need to be linked against some sort of fft. 
Coral requires to be linked to fftw3, and nothing else. The reason is that, although Intel MKL does provide wrappers to FFTW's interface, some of these wrappers are just empty shells (in particular, the planner for real-to-real cosine transforms is empty.). Thus it is important to link the code to FFTW, and not to swap the linking order for compilation.

In addition, Coral is linked against a patched version of `2decomp`. The patch requires that `2decomp` uses the `fftw3_f03` interface. 

Bottom line: use fftw3 for both coral and `2decomp`, keep MKL for linear algebra.

* * *
* * * 
[Back to home](./Home)
