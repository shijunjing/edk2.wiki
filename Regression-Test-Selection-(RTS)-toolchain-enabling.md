### Create build time toolchain to support Regression Test Selection (RTS)
Working branch: https://github.com/shijunjing/edk2/tree/RTS
1. CLANGRTS ToolChain, to build all modules’ LLVM IR bitcode 
```
jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork4$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -a IA32 -a X64 -t CLANGRTS -b DEBUG
```
2. LLVM IR reducer tool, to reduce the module IR basing on test case executed functions list
```

```