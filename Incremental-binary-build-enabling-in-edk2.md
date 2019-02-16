Incremental binary build is a extension work of the compiler cache enabling. And the incremental binary build is also a kind of build cache based method. For the compiler cache enabling work, see below links:
* [https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Linux](https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Linux)
* [https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Windows](https://github.com/shijunjing/edk2/wiki/Edk2-compiler-cache-enabling-steps-on-Windows)

Problem statement:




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