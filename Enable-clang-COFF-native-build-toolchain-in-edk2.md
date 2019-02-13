We've enabled the windows version clang tool-chain through the CLANG38 in edk2, which is based on ld.lld and has GCC style build options. The new CLANG38+ld.lld can pass edk2 build in both windows and Linux now. The enabling details: https://github.com/shijunjing/edk2/wiki/LLVM-LLD-linker-enabling-in-edk2-build

The Clang38 is good, but it need two link steps to generate Uefi executable binary: EFL binary firstly, then convert EFL to COFF with GenFw tool. Because the llvm linker offer a native COFF linker, lld-link, which can directly produce the COFF executable DLL binary for efi module. We don't need generate EFL binary firstly then convert EFL to COFF actually. 

The llvm linker owner suggest me to use clang-cl (clang MSVC interface compiler) + lld-link (llvm COFF linker) solution to directly produce the COFF native executable for Uefi in both Linux and Windows, which can avoid the ELF complex relocation convent and make the Linux build much easier. The “clang-cl + lld-link” solution support both PDB and dwarf debug info and looks can cover all Uefi build and debug requirements. 
See the background detail here: http://lists.llvm.org/pipermail/llvm-dev/2019-January/129749.html

Clang-CL is the driver program for clang that attempts to be compatible with MSVC’s cl.exe.
https://clang.llvm.org/docs/MSVCCompatibility.html

* 20190213
~/wksp_efi/lgao4/edk2$ export CLANGCL8_BIN=~/llvm/releaseinstall/bin/
~/wksp_efi/lgao4/edk2$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -a IA32 -a X64 -t CLANGCL8 -b DEBUG -m MdeModulePkg/Bus/Usb/UsbBusDxe/UsbBusDxe.inf
cd ~/wksp_efi/edk2
~/wksp_efi/edk2$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -b DEBUG -a IA32 -a X64 -t CLANG38
