Incremental binary build is a extension work of the compiler cache enabling, and apply more build cache beyond the compiling step. The incremental binary build overall is also a kind of build cache based method. For the compiler cache enabling work, see below links:
* [https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Linux](https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Linux)
* [https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Windows](https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Windows)

### What's the incremental binary build
In a clean build, after a change to a firmware source or configuration file, the build system identifies and executes only those build operations whose result has been invalidated by the change, while other parts can be reused and produced from the cache of a previous run.

### History
Edk2 tried to support the incremental binary build in before, but failed to get expected efficiency.
E.g. current edk2 build command has option to enable the hash-based caching in process as blow, which is to skip unchanged build part. But the build time duration is nearly same after enable it. 

* build --help
* --hash  Enable hash-based caching during build process.

### The failure major reasons: 
1. Not support to track start build at the changed part(Buttom-up), but always begin at the root to parse all(Top-down).
2. Too many cache missing in monolithic level. No multiple-layered dependency model to support the fine-grained build cache. 


### Problem statements:
Compared with state-of-art incremental build techniques, e.g. pluto[1] hybrid[2], the edk2 build has below problems to limit the incremental build efficiency as well as build cache efficiency:
1. Biggest problem: No Multiple-Layered Dependency Graph (DG) support. A fine-grained dependencies model usually need 2 layered DG at least (usually is Directed Acyclic Graph (DAG) based). Worse still, Edk2 doesn't design and use any dependency graph model internally, but fully depends on the Make (MS NMake or GCC Make) to solve the dependency and provide a simple form of incremental building. Neagu outlines the deficiencies of Make in greater detail in his article: What is wrong with make [http://freshmeat.sourceforge.net/articles/what-is-wrong-with-make](http://freshmeat.sourceforge.net/articles/what-is-wrong-with-make). No dependency graph model, no easy way to proactively trace dependency, track changes and know what build work has previously been done. 
* See a dependency graph model example：the Google Bazel build system graph model（named action graph）intro [https://docs.bazel.build/versions/master/bazel-overview.html#what-is-the-action-graph](https://docs.bazel.build/versions/master/bazel-overview.html#what-is-the-action-graph)
2. Approximation problem because of no Dynamic Dependencies support. Since Edk2 is bases on Make system, so all file and build dependencies must be declared statically as part of a build rule. As consequence, build rules often have to approximate their dependencies, as a missing dependency makes the build script unsound: A rule fails to execute despite a change to a file that is actually needed. On the other hand, an over approximation of dependencies limits incremental rebuilding: A rule executes because a file changed that is actually not needed. 
A good build system should allow all dependencies of a build rule to be dynamically discovered and support advanced dependency mechanisms that further reduce the over approximation of dependency declarations. [1]
3. Only Top-down algorithm in parsing phase, and no bottom up algorithm. which is always start at the parsing all platform dependency info... [2]. Current parsing phase is nearly 1/3 of overall build time(parsing, making and GenFds). 
4. Monolithic platform build scripts (dsc, fdf, dec), which is coarse-gained and need break down to module level...
5. No dependency query support

BTW, current Edk2 incremental build is not sound either, because the head files are not added as C file build require entities in make file at all. If the head file is updated, the incremental rebuild will fail to recompile the C file.

* Please Note: above limitations are the gaps with the academic state-of-art build techniques, not the real industry project build system. We don't need to fix all the limitations at once, e.g. limitation 2 is a optional if we are ok for over approximation of dependencies.

### Design
My enabling design and algorithm is inspired by the papers[1][2]:

Topological sorting
[https://en.wikipedia.org/wiki/Topological_sorting](https://en.wikipedia.org/wiki/Topological_sorting)

Python Directed acyclic graph implementation example
[https://ipython.org/ipython-doc/3/parallel/dag_dependencies.html](https://ipython.org/ipython-doc/3/parallel/dag_dependencies.html)

### Reference Papers and Build Tools:
* [1] A sound and optimal incremental build system with dynamic dependencies - OOPSLA’15
[https://dl.acm.org/citation.cfm?id=2814316](https://dl.acm.org/citation.cfm?id=2814316)
* [2] Scalable Incremental Building with Dynamic Task Dependencies - ASE'18
[https://dl.acm.org/citation.cfm?id=3238196](https://dl.acm.org/citation.cfm?id=3238196) 
* [3] Towards Predicting the Impact of Software Changes on Building Activities - ICSE'19
[https://arxiv.org/pdf/1901.07142.pdf](https://arxiv.org/pdf/1901.07142.pdf)
* [4] CloudBuild: Microsoft’s Distributed and Caching Build Service - ICSE'16
[https://dl.acm.org/citation.cfm?id=2889222](https://dl.acm.org/citation.cfm?id=2889222)
* [5] https://docs.bazel.build/versions/master/bazel-overview.html
* [6] https://en.wikipedia.org/wiki/Bazel_(software)
