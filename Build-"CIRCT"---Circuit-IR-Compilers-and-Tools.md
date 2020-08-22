
https://github.com/llvm/circt

```
jshi19@ub2-uefi-b01:~/llvm$ git clone https://github.com/llvm/circt.git
jshi19@ub2-uefi-b01:~/llvm$ cd circt/
```
change the submodule url from ssh to https
```
jshi19@ub2-uefi-b01:~/llvm/circt (master)$ vim .gitmodules
[submodule "llvm"]
        path = llvm
        url = https://github.com/circt/llvm.git

jshi19@ub2-uefi-b01:~/llvm/circt (master)$ git diff
diff --git a/.gitmodules b/.gitmodules
index 7a38ca9..69e4762 100644
--- a/.gitmodules
+++ b/.gitmodules
@@ -1,3 +1,3 @@
 [submodule "llvm"]
        path = llvm
-       url = git@github.com:circt/llvm.git
+       url = https://github.com/circt/llvm.git
```
```
jshi19@ub2-uefi-b01:~/llvm/circt (master)$ git submodule init
Submodule 'llvm' (https://github.com/circt/llvm.git) registered for path 'llvm'
jshi19@ub2-uefi-b01:~/llvm/circt (master)$ git submodule sync
Synchronizing submodule url for 'llvm'
jshi19@ub2-uefi-b01:~/llvm/circt (master)$ git submodule update
wait for ~ 5mins
Cloning into '/home/jshi19/llvm/circt/llvm'...
Submodule path 'llvm': checked out 'c89e46e767e25c426628f6365c577a3248634f1f'
```
