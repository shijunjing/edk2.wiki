## Enable the DG static program slicer for Edk2: https://github.com/mchalupa/dg

### Compiling DG from sources
```
jshi19@ub2-uefi-b01:~/llvm$ sudo apt install git cmake make llvm zlib1g-dev clang g++ python3
jshi19@ub2-uefi-b01:~/llvm$ git clone https://github.com/mchalupa/dg
jshi19@ub2-uefi-b01:~/llvm$ cd dg/
jshi19@ub2-uefi-b01:~/llvm/dg$ ~/llvm/clang+llvm-10.0.0-x86_64-linux-gnu-ubuntu-18.04/bin/clang -v
clang version 10.0.0
Target: x86_64-unknown-linux-gnu
Thread model: posix
InstalledDir: /home/jshi19/llvm/clang+llvm-10.0.0-x86_64-linux-gnu-ubuntu-18.04/bin
jshi19@ub2-uefi-b01:~/llvm/dg$ cmake -DLLVM_DIR=~/llvm/clang+llvm-10.0.0-x86_64-linux-gnu-ubuntu-18.04/lib/cmake/llvm/  -DCMAKE_VERBOSE_MAKEFILE=ON -DCMAKE_CXX_COMPILER=/home/jshi19/llvm/clang+llvm-10.0.0-x86_64-linux-gnu-ubuntu-18.04/bin/clang++ -DCMAKE_C_COMPILER=/home/jshi19/llvm/clang+llvm-10.0.0-x86_64-linux-gnu-ubuntu-18.04/bin/clang .
jshi19@ub2-uefi-b01:~/llvm/dg$ make -j 16
jshi19@ub2-uefi-b01:~/llvm/dg$ make check -j 16
171/171 Test  #12: bitvector1-fuzzing
86% tests passed, 24 tests failed out of 171
Total Test time (real) =  25.39 sec

```

### Debug DG in Eclipse
Install the Eclipse in ubuntu 18.04: https://www.hiroom2.com/2018/05/14/ubuntu-1804-eclipse-cdt-en/
```
jshi19@ub2-uefi-b01:~$ URL=https://www.eclipse.org/downloads/download.php
jshi19@ub2-uefi-b01:~$ ECLIPSE=/oomph/epp/oxygen/R/eclipse-inst-linux64.tar.gz
jshi19@ub2-uefi-b01:~$ MIRROR=1
jshi19@ub2-uefi-b01:~$ wget -q -O eclipse-inst-linux64.tar.gz   "${URL}?file=${ECLIPSE}&mirror_id=${MIRROR}"
jshi19@ub2-uefi-b01:~$ tar zxf eclipse-inst-linux64.tar.gz
jshi19@ub2-uefi-b01:~$ cd eclipse-installer/
jshi19@ub2-uefi-b01:~/eclipse-installer$ ./eclipse-inst
```
* After the installer launch, switch to advanced mode firstly:
![](https://github.com/shijunjing/WikiDoc/blob/master/EclipseInstall/AdvancedMode.jpg)

* Configure the network as 'manual' mode and set the http proxy:

![](https://github.com/shijunjing/WikiDoc/blob/master/EclipseInstall/ProxyHttp.jpg)
