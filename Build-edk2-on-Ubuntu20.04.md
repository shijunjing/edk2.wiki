### Problem 1


### Solution 1


### Problem 2
```
jshi19@ub2-uefi-b01:~/wksp_efi/edk2-2$ make -C BaseTools/
...
make -C BrotliCompress
make[2]: Entering directory '/home/jshi19/wksp_efi/edk2-2/BaseTools/Source/C/BrotliCompress'
make[2]: *** No rule to make target '/usr/include/x86_64-linux-gnu/bits/libio.h', needed by 'brotli/c/tools/brotli.o'.  Stop.
...
make[2]: *** No rule to make target '/usr/include/x86_64-linux-gnu/bits/_G_config.h', needed by 'brotli/c/tools/brotli.o'.  Stop.
...
make[2]: *** No rule to make target '/usr/include/x86_64-linux-gnu/bits/byteswap-16.h', needed by 'brotli/c/tools/brotli.o'.  Stop.
```
### Solution 2
Copy the below three libc6-dev header files from ubuntu18.04 to ubuntu20.04: 
```
/usr/include/x86_64-linux-gnu/bits/libio.h
/usr/include/x86_64-linux-gnu/bits/_G_config.h
/usr/include/x86_64-linux-gnu/bits/byteswap-16.h
```
* https://askubuntu.com/questions/1260661/libc6-dev-header-files-missing-on-ubuntu-20-04
* https://bugs.launchpad.net/ubuntu/+source/glibc/+bug/1888302/comments/3 "I just had to fetch libio.h and _G_config.h from an old Ubuntu 18.04 to compile a programme on 20.04."

