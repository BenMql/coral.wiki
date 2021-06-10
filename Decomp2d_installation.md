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

* * * 
### Testing the installation

Recent `gcc` compilers may generate trouble when `-O3` flags are used. For this reason, at line 51 of `${DECOMP2D_ROOT}/src/Makefile.inc` is set to `OPTIM=-O2` by default. All the test I have performed (with either `gcc` 5, 6, 9, 10, or a handful of intel compilers) indicate that transforms are correctly computed. However, Coral has a mode that allows for testing of the transforms themselves. [(See the page dedicated to the first run.)](./2_First_run) I recommand doing this quick test prior to performing any computation. Should the test fail (i.e., large errors are reported), I would recommand recompiling the `2decomp` library with a decreased level of optimization: `OPTIM=-O0` (line 51) and `CFLAGS=-O0` (line 58).   

* * *
### Dependency requirements explained

The regular version of `2decomp&fft` can be linked against many different Fourier transform libraries. Here, we are using a tweaked version, which accepts only linking against a modern version of `fftw3` (i.e. with a `fftw3.f03` file, as opposed to the legacy `fftw` which by now is very uncommon). The library has been tweaked with the standard fftw library in mind, not the MKL version (which should be avoided). 
* * *
* * * 
[Back to home](./Home)
