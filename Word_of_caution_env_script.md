[Back to home](./Home.md)
* * *
* * * 
## Compilation crashes or execution fails

Missing libraries at runtime, and failed compilation which fills `${CORAL_ROOT}` with object and module files are both the signature of unset environment variables: You probably forgot to `source` the environment-setting file after you modified it. After that, you can either rerun the executable, or clean all the `*.o` and `*.mod` files, `source` the script and recompile.
* * *
* * * 
[Back to home](./Home.md)
