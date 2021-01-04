[Back to home](./Home.md)
* * *
* * * 
## Dependency: The FFT library choice. Using Intel MKL's FFT instead of FFTW...

... is a bad idea. 
Long version: both the Coral and `2decomp` compute transforms and need to be linked against some sort of fft. 
Coral requires to be linked to fftw3, and nothing else. The reason is that, although Intel MKL does provide wrappers to FFTW's interface, some of these wrappers were just empty shells (in particular, the planner for real-to-real cosine transforms is empty.) What has taken a toll on the sanity of the writer is that these empty planners *would not even send an error message when called*. Thus it is important to link the code to FFTW, and not to swap the linking order for compilation.
That being said, in theory you could link coral to fftw3, while linking `2decomp` to the fft library of your choice. In practice, since we are using fftw3 for coral, why would we use another library for `2decomp`? For this reason, I provide a patch for `2decomp` only for the `fftw3_f03` interface only. 
Bottom line: use fftw3 for both coral and `2decomp`, keep MKL for linear algebra.

* * *
* * * 
[Back to home](./Home.md)
