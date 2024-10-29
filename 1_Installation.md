# Installation, Compilation and Maintenance
* * *
## Dependencies

Before we compile (and run) Coral, we need:

+ a Fortran compiler (gfortran, ifort, ...)
+ a MPI implementation (openmpi, mpich, ...) [Use openmpi if you can](./Word_of_caution_MPI_implementation)
+ the FFTW3 library. Installation is well documented on FFTW3's website. It may be as simple as: un-tar the archive, run the configure script, `make` and `make install`. Sequential or `MPI` routines are used depending on the version of coral that's being build: slabs or pencils.  [Be sure to use fftw3, and not Intel MKL's wrappers](./Word_of_caution_fftw)
+ the MKL library, obtained from Intel's website after a free registration. Installation is reasonably straightforward using the script they provide [e.g., there](https://software.intel.com/content/www/us/en/develop/tools/oneapi/base-toolkit/download.html)
+ on clusters, all the above is accessible via modules. 
+ optional: when building a `pencils` version of coral, an additional requirement is the `2decomp&fft` library, [preferably the modern version >2.0](https://github.com/2decomp-fft/2decomp-fft) (although using the [legacy version](./Decomp2d_installation) is possible).
+ optional: for post-processing, `python3` ideally with a recent `scipy >1.4.0` 

* * *
## First installation

Clone the git repository where suitable and define this folder as `${CORAL_ROOT}`:
```bash
cd /path/to/my/codes  
git clone https://github.com/BenMql/coral.git $PWD
cd coral
export CORAL_ROOT=${PWD}/
```

Alternatively you may want to [download a tarball of a given version](./Some_hacks#git-how-to-download-a-tarball-of-the-repository).
 
* * *
## Defining compilation options and variables

Use a brief shell scripts for defining environment variables, examples of which are located in `${CORAL_ROOT}/etc/set_env_examples/`. In particular, `set_env_template.sh` provides guidance for writing a script for your own machine. 

```bash
cd ${CORAL_ROOT}
cp ./etc/set_env_examples/set_env_template.sh ./set_env_myMachine.sh
vi set_env_myMachine.sh
chmod +x set_env_myMachine.sh
```
  
Optionally, feel free to mail me clusters environment files, so that to build a database of examples for future users. 

* * *
## Compilation
After creating the environment variables script, source it and compile:
```bash
cd ${CORAL_ROOT}
source ./set_env_myMachine.sh
make clean pencils
```
This will create the executable `S{CORAL_ROOT}/build/coral_LP.exe`
[Forgetting to source `set_env_myMachine.sh` before compilation or execution is a frequent source of errors](./Word_of_caution_env_script)

Alternatively (or additionally), you may compile the version of the code that relies on a 1D domain decomposition:
```bash
cd ${CORAL_ROOT}
source ./set_env_myMachine.sh
make clean slabs
```
This will create the executable `S{CORAL_ROOT}/build/coral_SL.exe`
