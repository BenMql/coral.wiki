[Back to home](./Home)
* * *
* * * 
Clone or download the source of the modified 2decomp library: `https://github.com/BenMql/2decomp_emptyFourierFourier`. Before compiling, we merely need to define the path to `fftw3` at the top of `./src/Makefile.inc`: 

```bash
cd /path/to/my/libraries/
git clone https://github.com/BenMql/2decomp_emptyFourierFourier.git
cd 2decomp_emptyFourierFourier
export DECOMP2D_ROOT=${PWD}
mkdir ./include
vi ./src/Makefile.inc
make
```

Some precisions on the dependency requirements: the regular version of `2decomp&fft` can be linked against many different Fourier transform libraries. Here, we are using a tweaked version, which accepts only linking against a modern version of `fftw3` (i.e. with a `fftw3.f03` file, as opposed to the legacy `fftw` which by now is very uncommon). The library has been tweaked with the standard fftw library in mind, not the MKL version (which should be avoided). 
* * *
* * * 
[Back to home](./Home)
