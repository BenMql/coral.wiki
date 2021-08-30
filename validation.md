We gather here the tests that users can perform to check that their installation of coral provides accurate results.

## The Fourier transforms
 
[The `2decomp&fft` installation can be tested separately.](./Decomp2d_test)

## Reference benchmarks

[Benchmark1](./benchmark01_rayleigh_benard) can be run as a quasi-automated test for linear solves. After running for about 20 minutes with a handful of cores, run `python linearGrowthrate_numerical_vs_analytical.py`. During the initial period of exponential growth, the growthrate of kinetic energy (blue line) should asymptote the analytic prediction (black dashed line). 