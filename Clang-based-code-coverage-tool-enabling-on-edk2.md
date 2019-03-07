Useful link:
"http://logan.tw/posts/2015/04/28/check-code-coverage-with-clang-and-lcov/":http://logan.tw/posts/2015/04/28/check-code-coverage-with-clang-and-lcov/

Try to enable a compiler instrumentation based code coverage tool for edk2 DXE phase

Target usage demo:

    ~/wksp_efi/edk2-fork$ git checkout clang_code_coverage
    ~/wksp_efi/edk2-fork$ build -t CLANGCOV38 -p OvmfPkg/OvmfPkgIa32X64.dsc -a IA32 -a X64 -b NOOPT -m  MdeModulePkg/Application/HelloWorld/HelloWorld.inf
    ~/wksp_efi/edk2-fork$ build -t CLANG38 -p OvmfPkg/OvmfPkgIa32X64.dsc -a IA32 -a X64 -b NOOPT
    ~/wksp_efi/edk2-fork$ cd Build/rootfs/
    ~/wksp_efi/edk2-fork/Build/rootfs$ cp ../Ovmf3264/NOOPT_CLANGCOV38/X64/HelloWorld.efi .
    ~/wksp_efi/edk2-fork/Build/rootfs$ qemu-system-x86_64 -nographic -global isa-debugcon.iobase=0x402 -debugcon file:serial.log -pflash ../Ovmf3264/NOOPT_CLANG38/FV/OVMF.fd -hda fat:. -net none
Then, boot into shell and run HelloWorld.efi as below

    FS0:\> HelloWorld.efi
    GcdaCovLibConstructor begin
    GcdaCovLibConstructor: preinit function pointers size = 0x0000000000000000
    GcdaCovLibConstructor: init function pointers size = 0x000000000000005D
    llvm_gcda_summary_info is called,fn address =0x0000000005FBD610
    llvm_gcda_emit_arcs is called,fn address =0x0000000005FBD660
    llvm_gcda_emit_function is called,fn address =0x0000000005FBD6B0
    llvm_gcda_start_file is called,fn address =0x0000000005FBD710
    llvm_gcda_end_file is called,fn address =0x0000000005FBD760
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    llvm_gcov_init is called, wfn= 0x0000000005FC9D50 and ffn= 0x0000000000000000
    GcdaCovLibConstructor: ctors function pointers size = 0x0000000000000000
    GcdaCovLibConstructor done
    UEFI Hello World!
    GcdaCovLibDestructor begin
    GcdaCovLibDestructor: fini function pointers size = 0x0000000000000000
    llvm_writeout_files is called,curr->fn =0x0000000005FC9D50
system hang!!!

or directly build all modules:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ build -t CLANGCOV38 -p OvmfPkg/OvmfPkgIa32X64.dsc -a IA32 -a X64 -b NOOPT

currently, finish the clang Gcov/Lcov profile instrumentation in build and blank instrumentation Libs. Need to debug the Uefi version instrumentation API Libs (e.g. __llvm_gcov_init, llvm_gcda_emit_function, etc.). These APIs are defined in D:\Project\LLVM\llvm\projects\compiler-rt\lib\profile\GCDAProfiling.c. 

The show stopper issue is the below code invoke the llvm_gcov_init(fn_ptr wfn, fn_ptr ffn), but the passed in wfn and ffn functions pointer values are not correct, see above HelloWorld run hang. Don't know what's wrong and why the instrumented __llvm_gcov_init cannot pass in correct wfn and ffn.
<pre><code>

  for (int i = 0; i < size; i++){
    (*__init_array_start [i]) (0, 0, 0);
  }

</code></pre>
To implement these GCOV run-time instrumentation API, you need understand the .gcno and .gcda file formats. 
For the .gcno and .gcda file formats, see below links.
"https://gcc.gnu.org/onlinedocs/gcc/Gcov-Data-Files.html":https://gcc.gnu.org/onlinedocs/gcc/Gcov-Data-Files.html

