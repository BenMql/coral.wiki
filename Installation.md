[Back to home](./Home.md)
* * *
* * * 
# Installation, Compilation and Maintenance
* * *
## Dependency

Before we compile (and run) Coral, we need:

+ a Fortran compiler (gfortran, ifort, ...)
+ a MPI implementation (openmpi, mpich, ...) [Use openmpi if you can](./MPI_implementation.md)
+ the FFTW3 library. Installation is well documented on FFTW3's website. It may be as simple as: un-tar the archive, run the configure script, `make` and `make install`. Only sequential routines are called, no need to compile with mpi support.  [Be sure to use fftw3, and not intel MKL's wrappers](./fftw_vs_mkl.md)
+ the MKL library, obtained from Intel's website after a free registration. Installation is reasonnably straightforward using the script they provide
+ on clusters, all the above is accessible via modules. 
+ the last requirement is the `2decomp&fft` library. This is the only dependency which needs manual installation on clusters. Fortunately, the installation is relatively straighforward [and detailled there,](./2Decomp_Installation.md)

* * *
## First installation

Clone the git repository wherever it belongs on your computer. My personal habit is to gather all codes I develop in my `${HOME}/dev` directory. Cloning coral for the first time, I would type:
```
$ cd ${HOME}/dev
$ git clone https://github.com/BenMql/coral.git
```
A directory is named `coral` is created. Make a mental note of the full path of this directory (`${HOME}/dev/coral` in my case). We refer to it as `${CORAL_ROOT}` everywhere else on this wiki.  


* * *
## Defining compilation options and variables
Copy to the directory `${CORAL_ROOT}` one of the shell scripts for defining environment variables, which are found in `${CORAL_ROOT}/etc/set_env_examples/`. If you don't find your machine in the list, get `set_env_template.sh` and edit the template so that environment variables are defined correctly on your machine. *N.B.: Blanca and Summit users, see set_env_occigen.sh as a starting point. For inspiration, I left the old set_env_blanca.sh and set_env_summit.sh. However, those are now deprecated and will not work with the current version of Coral: first because they don't define the path for 2decomp lib; second because they load intelmpi module, which I think creates [massive memory leaks with 2decomp](./MPI_implementation.md). This should be changed for whichever version of openmpi is available on these clusters. The points of keeping these deprecated files is that, as you can see, Blanca needs the I_MPI_FABRIC line, in contrast to summit.*
  
Once you're happy with the environment-setting file, make it executable (`chmod +x file_name.sh`) and optionnally, mail it to me (so that I add it to the database of examples for future users). 
* * *
## Compilation
From the `${CORAL_ROOT}` directory, source the script for creating environment variables and compile!
```
$ cd ${CORAL_ROOT}
$ source ./set_env_myMachine.sh
$ make clean pencils
```
This will create the executable `S{CORAL_ROOT}/build/coral_LP.exe`
If unexpected crashes happen, [don't forget to source the environment defining script](./env_script.md)
 



* * *
* * * 
[Back to home](./Home.md)
