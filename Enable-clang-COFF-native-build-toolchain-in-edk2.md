We've enabled the windows version clang tool-chain through the CLANG38 in edk2, which is based on ld.lld and has GCC style build options. The new CLANG38+ld.lld can pass edk2 build in both windows and Linux now. The enabling details: https://github.com/shijunjing/edk2/wiki/LLVM-LLD-linker-enabling-in-edk2-build

The Clang38 is good, but it need two link steps to generate Uefi executable binary: EFL binary firstly, then convert EFL to COFF with GenFw tool. Because the llvm linker offer a native COFF linker, lld-link, which can directly produce the COFF executable DLL binary for efi module. We don't need generate EFL binary firstly then convert EFL to COFF actually. So, this work is to try enable the clang-cl + lld-link as a COFF native build tool-chain which can directly produce COFF Uefi binary and work in both windows and Linux.

This idea is suggested from llvm linker community: http://lists.llvm.org/pipermail/llvm-dev/2019-January/129749.html

Clang-CL is the driver program for clang that attempts to be compatible with MSVC’s cl.exe.
https://clang.llvm.org/docs/MSVCCompatibility.html