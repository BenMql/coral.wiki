[Back to home](./Home)
* * *
* * * 
Clone or download the source of the modified 2decomp library: `https://github.com/BenMql/2decomp_emptyFourierFourier`

Thereafter, we refer to the full path to this directory as  `${DECOMP2D_ROOT}`. Get in the directory. Many makefiles already exists for the library itself and examples. We merely need to create the `./src/Makefile.inc` and tweak it slightly for our needs. Get one of the template and start editing it with your favorite text editor:

``` 
cd ${DECOMP2D_ROOT}
mkdir ./include
cp ./src/Makefile.inc.x86 ./src/Makefile.inc
vi ./src/Makefile.inc
```
Check that `OPTIONS=-DDOUBLE_PREC`. Define `FFT=fftw3_f03` (instead of `generic`). Ignore the `MKL_PATH`--we use `mkl` for linear algebra, not for the transforms. Define the proper path for fftw. On the Occigen cluster, it is as simple as: `FFTW_PATH=$(FFTW3_ROOT)`, where `$FFTW3_ROOT` is an environment variable defined after loading the `fftw3` module. Save, quit, and type `make` from the `${DECOMP2D_ROOT}` directory, which will compile the library for you.

* * *
* * * 
[Back to home](./Home)
