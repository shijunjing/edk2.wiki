This page focus on the design of module-level build cache, which is to reuse all module built results (including all intermediate artifacts, parsing result, makefile, obj files, debug symbol files, linking executable files, etc.) from the cache of a previous run, and not rebuild the module if possible. The work focus on below two questions:
1. How to define and track a edk2 module's content and its dependency content which grantee a deterministic build result.
2. How to quickly tell whether or not a module is cache miss or cache hit in a new clean build. In other words, to tell whether we need rebuild a module.

### Background:
See the background details in https://github.com/shijunjing/edk2/wiki/Incremental-binary-build-enabling-in-edk2

* 20190301

LLVM linker owner happen to propose a linker based dependency graph feature, which is very helpful to capture the edk2 module's accurate dependency efficiently. See mail thread: http://lists.llvm.org/pipermail/llvm-dev/2019-February/130649.html

LLVM linker owner offer a POC patch on lld to output the module dependency: http://lists.llvm.org/pipermail/llvm-dev/2019-February/130661.html, and I'm testing the patch.

