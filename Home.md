![baniere.png](http://www.normalesup.org/~benmiquel/misc/baniere.png)

# Coral v1.3, Reference Manual


Coral is a spectral PDEs solver for the plane-layer geometry, written in modern Fortran and highly scalable. User-defined differential equations are entered as mere text files. Owing to its scalability, Coral is suitable for studies of widely different complexity: from quick exploratory, prototyping studies on laptops and desktop computers at moderate resolution (say 96 cubed), to demanding cutting-edge analysis of turbulent flows on HPC architectures using large grids (say 2304 cubed and larger). The user-friendly interface makes Coral accessible to both seasoned scientists and students.


The name comes from the initial motivation, which was **Co**nvection in **Ra**pidly rotating **L**ayers (even though the code has now a much more general scope).

The current version is v1.3.1 ([History](./versions).)

## Content

### Tutorials
+ [Installation](./1_Installation)
+ [First Run](./2_First_run)
+ [Restarting a run](./3_Restarting_a_run)
+ [Data vizualisation](./4_Data_visualisation)

### Reference
+ [Input files--Overview](./5_Input_files)
+ [Input files--Equations](https://github.com/BenMql/coral/tree/master/doc): python notebooks with TeX formulas
+ [Common issues](./6_Common_issues)

### Benchmarks and examples
+ [Rayleigh-Bénard](./benchmark01_rayleigh_benard)
+ [Rotating Rayleigh-Bénard](./benchmark02_RRBC_julien_JFM96)
+ [Rotating convective dynamo](./benchmark03_rotating_convective_MHD)

### Citation
+ Please [cite](./citation) Coral if you use it for your research project

![coral.jpg](http://www.normalesup.org/~benmiquel/misc/coral.jpg)
