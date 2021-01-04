[Back to home](./Home.md)
* * *
* * * 
# Installation, Compilation and Maintenance
* * *
## Dependencies

Before we compile (and run) Coral, we need:

+ a Fortran compiler (gfortran, ifort, ...)
+ a MPI implementation (openmpi, mpich, ...) [Use openmpi if you can](./Word_of_caution_MPI_implementation)
+ the FFTW3 library. Installation is well documented on FFTW3's website. It may be as simple as: un-tar the archive, run the configure script, `make` and `make install`. Only sequential routines are called, no need to compile with mpi support.  [Be sure to use fftw3, and not intel MKL's wrappers](./Word_of_caution_fftw)
+ the MKL library, obtained from Intel's website after a free registration. Installation is reasonnably straightforward using the script they provide
+ on clusters, all the above is accessible via modules. 
+ the last requirement is the patched `2decomp&fft` library. This is the only dependency which needs manual installation on clusters. Fortunately, the installation is relatively straighforward [and detailled there,](./Decomp2d_installation)

* * *
## First installation

Clone the git repository wherever it belongs on your computer. My personal habit is to gather all codes I develop in my `${HOME}/dev` directory. Cloning coral for the first time, I would type:
```
$ cd ${HOME}/dev
$ git clone https://github.com/BenMql/coral.git
```
A directory named `coral` is created. Make a mental note of the full path of this directory. We refer to it as `${CORAL_ROOT}` everywhere else on this wiki.  


* * *
## Defining compilation options and variables
Copy to the directory `${CORAL_ROOT}` one of the shell scripts for defining environment variables, which are found in `${CORAL_ROOT}/etc/set_env_examples/`. If you don't find your machine in the list, get `set_env_template.sh` and edit the template so that environment variables are defined correctly on your machine. For clusters, `set_env_occigen.sh` may be a good starting point. *N.B.: set_env_blanca.sh and set_env_summit.sh are deprecated*
  
Once you're happy with the environment-setting file, make it executable (`chmod +x set_env_myMachine.sh`). Optionnally, feel free to mail me clusters environment files, so that to build a database of examples for future users. 
* * *
## Compilation
From the `${CORAL_ROOT}` directory, source the script for creating environment variables and compile!
```
$ cd ${CORAL_ROOT}
$ source ./set_env_myMachine.sh
$ make clean pencils
```
This will create the executable `S{CORAL_ROOT}/build/coral_LP.exe`
[Forgetting to source `set_env_myMachine.sh` before compilation or execution is a frequent source of errors](./Word_of_caution_env_script)
 



* * *
* * * 
[Back to home](./Home.md)
