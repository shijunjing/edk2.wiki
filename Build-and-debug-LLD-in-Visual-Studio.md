## Debug the CLANGPDB toolchain debug issue
Please note to keep the debug version lld same version (llvm 9.0) as the release one which use to build edk2. The different version LLVM tools (e.g. clang and lld) cannot be mixed to use and debug.
 
### Build LLVM9.0 LLD in Visual Studio 2017
```
C:\steven\LLVM>git clone https://github.com/llvm/llvm-project.git
C:\steven\LLVM>cd llvm-project
C:\steven\LLVM\llvm-project>git checkout llvmorg-9.0.0
C:\steven\LLVM\llvm-project>mkdir _build_debug
C:\steven\LLVM\llvm-project>mkdir _install_debug
C:\steven\LLVM\llvm-project>cd _build_debug
C:\steven\LLVM\llvm-project\_build_debug>cmake ..\llvm -G "Visual Studio 15 2017" -DLLVM_TARGETS_TO_BUILD="X86" -DCMAKE_VERBOSE_MAKEFILE=ON  -DCMAKE_BUILD_TYPE="Debug" -DLLVM_ENABLE_ASSERTIONS=ON -Thost=x64 -DLLVM_ENABLE_PROJECTS=lld  -DCMAKE_INSTALL_PREFIX=C:\steven\LLVM\llvm-project\_install_debug
click the C:\steven\LLVM\llvm-project>_build_debug\LLVM.sln to launch the Visual Studio 2017
```

### Build edk2 OVMF via CLANGPDB toolchain with LLVM9.0:
Pls refer to https://github.com/lgao4/edk2/tree/CLANG9
```
C:\steven>git clone https://github.com/tianocore/edk2.git
C:\steven>cd edk2
C:\steven\edk2>clang -v
clang version 9.0.0 (tags/RELEASE_900/final)
Target: x86_64-pc-windows-msvc
Thread model: posix
InstalledDir: C:\Program Files\LLVM\bin
C:\steven\edk2>lld-link --version
LLD 9.0.0

C:\steven\edk2>edksetup.bat ForceRebuild
C:\steven\edk2>set CLANG_HOST_BIN=n
C:\steven\edk2>set IASL_PREFIX=C:\Asl\
C:\steven\edk2>build -a IA32 -a X64 -p OvmfPkg\OvmfPkgIa32X64.dsc -t CLANGPDB > build.log 2>&1
```

### Build Simics BoardX58Ich10 via CLANGPDB toolchain with LLVM9.0:
```
C:\steven>rmdir Build /s /q
C:\steven>rmdir Conf /s /q
C:\steven\edk2>cd C:\steven\edk2-platforms\Platform\Intel
C:\steven\edk2-platforms\Platform\Intel>set CLANG_HOST_BIN=n
C:\steven\edk2-platforms\Platform\Intel>set IASL_PREFIX=C:\Asl\
C:\steven\edk2-platforms\Platform\Intel>set CLANG_BIN=C:\Program Files\LLVM\bin\
C:\steven\edk2-platforms\Platform\Intel>python build_bios.py -p BoardX58Ich10 -t CLANGPDB
```

### The PDB File Format
* https://llvm.org/docs/PDB/index.html
* https://github.com/Microsoft/microsoft-pdb