[Back to home](./Home)
* * *
* * * 
Clone or download the source of the modified 2decomp library: `https://github.com/BenMql/2decomp_emptyFourierFourier`. Before compiling, we merely need to create `./src/Makefile.inc` from one of the template/examples: 

``` 
cd /path/to/my/libraries/
git clone https://github.com/BenMql/2decomp_emptyFourierFourier.git
cd 2decomp_emptyFourierFourier
export DECOMP2D_ROOT=$(PWD)
mkdir ./include
cp ./src/Makefile.inc.x86 ./src/Makefile.inc
vi ./src/Makefile.inc
make
```
While editing `./src/Makefile.inc`, make sure that `OPTIONS=-DDOUBLE_PREC` and define `FFT=fftw3_f03` (instead of `generic`). Ignore the `MKL_PATH`--we use `mkl` for linear algebra, not for the transforms. Define the proper path for fftw. 

* * *
* * * 
[Back to home](./Home)
