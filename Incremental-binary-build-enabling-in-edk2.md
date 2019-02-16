Incremental binary build is a extension work of the compiler cache enabling. And the incremental binary build is also a kind of build cache based method. For the compiler cache enabling work, see below links:
* [https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Linux](https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Linux)
* [https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Windows](https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Windows)

### What's the incremental binary build
In a clean build, after a change to a firmware source or configuration file, the build system identifies and executes only those build operations whose result has been invalidated by the change, while other parts can be reused and produced from the cache of a previous run.

### History
We tried to enable the incremental binary build in edk2, but failed to get expected efficiency.
E.g. current edk2 build command has option to enable the hash-based caching in process as blow, which is to skip unchanged build part. But the build time duration is nearly same after enable it, because too many cache miss.

* build --help
* --hash  Enable hash-based caching during build process.

The overall reason is current edk2 build system only support too coarse-grained dependencies model in both script design and algorithm, which is very hard to efficiently apply the build cache.

### Problem statements:
Compared with state-of-art incremental build techniques, e.g. pluto[1] hybrid[2], the edk2 build has below problems to limit the efficient and sound:
1. No Multiple-Layered Dependency Graph (DG) support. A fine-grained dependencies model usually need 2 layered DG at least.
2. No Dynamic Dependencies support.
3. Only Top-down in parsing phase which 
4. Monolithic platform build scripts (dsc, fdf, dec), which is coarse-gained and need break down to module level


The enabling design and algorithm is inspired by below papers:

* [1] A sound and optimal incremental build system with dynamic dependencies - OOPSLA’15
[https://dl.acm.org/citation.cfm?id=2814316](https://dl.acm.org/citation.cfm?id=2814316)
* [2] Scalable Incremental Building with Dynamic Task Dependencies - ASE'18
[https://dl.acm.org/citation.cfm?id=3238196](https://dl.acm.org/citation.cfm?id=3238196) 
* [3] Towards Predicting the Impact of Software Changes on Building Activities - ICSE'19
[https://arxiv.org/pdf/1901.07142.pdf](https://arxiv.org/pdf/1901.07142.pdf)
* [4] CloudBuild: Microsoft’s Distributed and Caching Build Service - ICSE'16
[https://dl.acm.org/citation.cfm?id=2889222](https://dl.acm.org/citation.cfm?id=2889222)

Topological sorting
[https://en.wikipedia.org/wiki/Topological_sorting](https://en.wikipedia.org/wiki/Topological_sorting)