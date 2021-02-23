[Back to home](./Home)
* * *
* * * 
Clone or download the source of the modified 2decomp library: `https://github.com/BenMql/2decomp_emptyFourierFourier`. Before compiling, we merely need to define the path to `fftw3` (standard, not MKL's) at the top of `./src/Makefile.inc`: 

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
* * * 
[Back to home](./Home)
