Edk2 AST parser based on Clang LibTooling and LibASTMatchers [https://github.com/shijunjing/edk2/wiki/Try-tutorial-for-building-tools-using-LibTooling-and-LibASTMatchers](https://github.com/shijunjing/edk2/wiki/Try-tutorial-for-building-tools-using-LibTooling-and-LibASTMatchers)

### Linux build:
```
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ git status
On branch edk2-metrics

jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DCMAKE_BUILD_TYPE="MinSizeRel" -DLLVM_TARGETS_TO_BUILD="X86" -DCMAKE_INSTALL_PREFIX=../minsizerelinstall/ -DLLVM_ENABLE_Z3_SOLVER=OFF -DLLVM_CCACHE_BUILD=ON
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ ninja edk2-ast-parser
jshi19@ub2-uefi-b01:~/llvm/llvm-project/LibASTMatchersTutorial$ bin/edk2-ast-parser ~/llvm/wrongcode/loop-convert/simple-loops.cc
Error while trying to load a compilation database:
Could not auto-detect compilation database for file "/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc"
No compilation database found in /home/jshi19/llvm/wrongcode/loop-convert or any parent directory
fixed-compilation-database: Error while opening fixed database: No such file or directory
json-compilation-database: Error while opening JSON database: No such file or directory
Running without flags.
FunctionPrinter is called:0times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_cookie_init:380:13
FunctionPrinter is called:1times
... ...
/usr/include/stdio.h:ftrylockfile:844:12
FunctionPrinter is called:117times
/usr/include/stdio.h:funlockfile:847:13
FunctionPrinter is called:118times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:DMA_Read:6:6
FunctionDecl 0x55fd1926a680 </home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:6:1, line:18:1> line:6:6 used DMA_Read 'void (void *, int)'
|-ParmVarDecl 0x55fd1926a520 <col:15, col:22> col:22 buffer 'void *'
|-ParmVarDecl 0x55fd1926a5a0 <col:30, col:34> col:34 used size 'int'
`-CompoundStmt 0x55fd1926c028 <col:39, line:18:1>
  |-DeclStmt 0x55fd1926a870 <line:8:3, line:4:35>
  | `-VarDecl 0x55fd1926a748 <line:8:3, line:4:21> line:8:7 used datalen 'int' cinit
  |   `-ImplicitCastExpr 0x55fd1926a858 <col:17, line:4:21> 'int' <LValueToRValue>
  |     `-UnaryOperator 0x55fd1926a840 <line:8:17, line:4:21> 'volatile int' lvalue prefix '*' cannot overflow
  |       `-CStyleCastExpr 0x55fd1926a818 <line:8:18, line:4:21> 'volatile int *' <IntegralToPointer>
  |         `-IntegerLiteral 0x55fd1926a7b0 <col:21> 'long' 140729166944016
  |-NullStmt 0x55fd1926a888 <line:8:44>
  |-CallExpr 0x55fd1926aa48 <line:9:3, col:34> 'int'
  | |-ImplicitCastExpr 0x55fd1926aa30 <col:3> 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
  | | `-DeclRefExpr 0x55fd1926a9a8 <col:3> 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
  | |-ImplicitCastExpr 0x55fd1926aa78 <col:10> 'const char *' <ArrayToPointerDecay>
  | | `-StringLiteral 0x55fd1926a960 <col:10> 'const char [13]' lvalue "datalen=%d \n"
  | `-ImplicitCastExpr 0x55fd1926aa90 <col:27> 'int' <LValueToRValue>
  |   `-DeclRefExpr 0x55fd1926a988 <col:27> 'int' lvalue Var 0x55fd1926a748 'datalen' 'int'
  `-IfStmt 0x55fd1926c000 <line:10:3, line:17:3> has_else
    |-BinaryOperator 0x55fd1926ab18 <line:10:6, col:14> 'bool' '>='
    | |-ImplicitCastExpr 0x55fd1926aae8 <col:6> 'int' <LValueToRValue>
    | | `-DeclRefExpr 0x55fd1926aaa8 <col:6> 'int' lvalue ParmVar 0x55fd1926a5a0 'size' 'int'
    | `-ImplicitCastExpr 0x55fd1926ab00 <col:14> 'int' <LValueToRValue>
    |   `-DeclRefExpr 0x55fd1926aac8 <col:14> 'int' lvalue Var 0x55fd1926a748 'datalen' 'int'
    |-CompoundStmt 0x55fd1926ae20 <col:22, line:14:3>
    | |-CallExpr 0x55fd1926ac68 <line:11:5, col:33> 'int'
    | | |-ImplicitCastExpr 0x55fd1926ac50 <col:5> 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
    | | | `-DeclRefExpr 0x55fd1926ac30 <col:5> 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
    | | `-ImplicitCastExpr 0x55fd1926ac90 <col:12> 'const char *' <ArrayToPointerDecay>
    | |   `-StringLiteral 0x55fd1926ac00 <col:12> 'const char [19]' lvalue "Start reading DMA\n"
    | `-CallExpr 0x55fd1926ade0 <line:13:5, col:41> 'int'
    |   |-ImplicitCastExpr 0x55fd1926adc8 <col:5> 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
    |   | `-DeclRefExpr 0x55fd1926ada8 <col:5> 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
    |   `-ImplicitCastExpr 0x55fd1926ae08 <col:12> 'const char *' <ArrayToPointerDecay>
    |     `-StringLiteral 0x55fd1926ad70 <col:12> 'const char [27]' lvalue "DMA transfer is triggered\n"
    `-CompoundStmt 0x55fd1926bfe8 <line:14:8, line:17:3>
      `-CallExpr 0x55fd1926bfa8 <line:15:5, col:36> 'int'
        |-ImplicitCastExpr 0x55fd1926bf90 <col:5> 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
        | `-DeclRefExpr 0x55fd1926bf70 <col:5> 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
        `-ImplicitCastExpr 0x55fd1926bfd0 <col:12> 'const char *' <ArrayToPointerDecay>
          `-StringLiteral 0x55fd1926bf40 <col:12> 'const char [22]' lvalue "Buffer is too small.\n"
FunctionPrinter is called:119times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:printf:9:3
CallExpr 0x55fd1926aa48 'int'
|-ImplicitCastExpr 0x55fd1926aa30 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
| `-DeclRefExpr 0x55fd1926a9a8 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
|-ImplicitCastExpr 0x55fd1926aa78 'const char *' <ArrayToPointerDecay>
| `-StringLiteral 0x55fd1926a960 'const char [13]' lvalue "datalen=%d \n"
`-ImplicitCastExpr 0x55fd1926aa90 'int' <LValueToRValue>
  `-DeclRefExpr 0x55fd1926a988 'int' lvalue Var 0x55fd1926a748 'datalen' 'int'
FunctionPrinter is called:120times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:printf:11:5
CallExpr 0x55fd1926ac68 'int'
|-ImplicitCastExpr 0x55fd1926ac50 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
| `-DeclRefExpr 0x55fd1926ac30 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
`-ImplicitCastExpr 0x55fd1926ac90 'const char *' <ArrayToPointerDecay>
  `-StringLiteral 0x55fd1926ac00 'const char [19]' lvalue "Start reading DMA\n"
FunctionPrinter is called:121times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:printf:13:5
CallExpr 0x55fd1926ade0 'int'
|-ImplicitCastExpr 0x55fd1926adc8 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
| `-DeclRefExpr 0x55fd1926ada8 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
`-ImplicitCastExpr 0x55fd1926ae08 'const char *' <ArrayToPointerDecay>
  `-StringLiteral 0x55fd1926ad70 'const char [27]' lvalue "DMA transfer is triggered\n"
FunctionPrinter is called:122times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:printf:15:5
CallExpr 0x55fd1926bfa8 'int'
|-ImplicitCastExpr 0x55fd1926bf90 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
| `-DeclRefExpr 0x55fd1926bf70 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
`-ImplicitCastExpr 0x55fd1926bfd0 'const char *' <ArrayToPointerDecay>
  `-StringLiteral 0x55fd1926bf40 'const char [22]' lvalue "Buffer is too small.\n"
FunctionPrinter is called:123times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:main:27:5
FunctionDecl 0x55fd1926c2b0 </home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:27:1, line:38:1> line:27:5 main 'int ()'
`-CompoundStmt 0x55fd1926cad0 <line:28:1, line:38:1>
  |-DeclStmt 0x55fd1926c460 <line:29:3, col:20>
  | `-VarDecl 0x55fd1926c3f8 <col:3, col:19> col:7 used buffer 'int [256]'
  |-DeclStmt 0x55fd1926c558 <line:30:3, col:30>
  | `-VarDecl 0x55fd1926c4b8 <col:3, col:22> col:12 used fun_ptr 'FUN_CALL':'void (*)(void *, int)' cinit
  |   `-ImplicitCastExpr 0x55fd1926c540 <col:22> 'void (*)(void *, int)' <FunctionToPointerDecay>
  |     `-DeclRefExpr 0x55fd1926c520 <col:22> 'void (void *, int)' lvalue Function 0x55fd1926a680 'DMA_Read' 'void (void *, int)'
  |-ForStmt 0x55fd1926ca68 <line:31:3, line:35:3>
  | |-DeclStmt 0x55fd1926c610 <line:31:8, col:17>
  | | `-VarDecl 0x55fd1926c588 <col:8, col:16> col:12 used i 'int' cinit
  | |   `-IntegerLiteral 0x55fd1926c5f0 <col:16> 'int' 0
  | |-<<<NULL>>>
  | |-BinaryOperator 0x55fd1926c680 <col:19, col:23> 'bool' '<'
  | | |-ImplicitCastExpr 0x55fd1926c668 <col:19> 'int' <LValueToRValue>
  | | | `-DeclRefExpr 0x55fd1926c628 <col:19> 'int' lvalue Var 0x55fd1926c588 'i' 'int'
  | | `-IntegerLiteral 0x55fd1926c648 <col:23> 'int' 5
  | |-UnaryOperator 0x55fd1926c6c0 <col:26, col:27> 'int' postfix '++'
  | | `-DeclRefExpr 0x55fd1926c6a0 <col:26> 'int' lvalue Var 0x55fd1926c588 'i' 'int'
  | `-CompoundStmt 0x55fd1926ca40 <col:30, line:35:3>
  |   |-CallExpr 0x55fd1926c7e8 <line:32:5, col:42> 'int'
  |   | |-ImplicitCastExpr 0x55fd1926c7d0 <col:5> 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
  |   | | `-DeclRefExpr 0x55fd1926c7b0 <col:5> 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
  |   | |-ImplicitCastExpr 0x55fd1926c818 <col:12> 'const char *' <ArrayToPointerDecay>
  |   | | `-StringLiteral 0x55fd1926c760 <col:12> 'const char [20]' lvalue "buffer address=%p \n"
  |   | `-ImplicitCastExpr 0x55fd1926c830 <col:36> 'int *' <ArrayToPointerDecay>
  |   |   `-DeclRefExpr 0x55fd1926c790 <col:36> 'int [256]' lvalue Var 0x55fd1926c3f8 'buffer' 'int [256]'
  |   |-CallExpr 0x55fd1926c908 <line:33:5, col:27> 'void'
  |   | |-ImplicitCastExpr 0x55fd1926c8f0 <col:5> 'void (*)(void *, int)' <FunctionToPointerDecay>
  |   | | `-DeclRefExpr 0x55fd1926c8d0 <col:5> 'void (void *, int)' lvalue Function 0x55fd1926a680 'DMA_Read' 'void (void *, int)'
  |   | |-ImplicitCastExpr 0x55fd1926c950 <col:14> 'void *' <BitCast>
  |   | | `-ImplicitCastExpr 0x55fd1926c938 <col:14> 'int *' <ArrayToPointerDecay>
  |   | |   `-DeclRefExpr 0x55fd1926c890 <col:14> 'int [256]' lvalue Var 0x55fd1926c3f8 'buffer' 'int [256]'
  |   | `-IntegerLiteral 0x55fd1926c8b0 <col:22> 'int' 256
  |   `-CallExpr 0x55fd1926c9e0 <line:34:5, col:27> 'void'
  |     |-ImplicitCastExpr 0x55fd1926c9c8 <col:5> 'FUN_CALL':'void (*)(void *, int)' <LValueToRValue>
  |     | `-DeclRefExpr 0x55fd1926c968 <col:5> 'FUN_CALL':'void (*)(void *, int)' lvalue Var 0x55fd1926c4b8 'fun_ptr' 'FUN_CALL':'void (*)(void *, int)'
  |     |-ImplicitCastExpr 0x55fd1926ca28 <col:14> 'void *' <BitCast>
  |     | `-ImplicitCastExpr 0x55fd1926ca10 <col:14> 'int *' <ArrayToPointerDecay>
  |     |   `-DeclRefExpr 0x55fd1926c988 <col:14> 'int [256]' lvalue Var 0x55fd1926c3f8 'buffer' 'int [256]'
  |     `-IntegerLiteral 0x55fd1926c9a8 <col:22> 'int' 1280
  `-ReturnStmt 0x55fd1926cac0 <line:37:3, col:10>
    `-IntegerLiteral 0x55fd1926caa0 <col:10> 'int' 0
FunctionPrinter is called:124times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:printf:32:5
CallExpr 0x55fd1926c7e8 'int'
|-ImplicitCastExpr 0x55fd1926c7d0 'int (*)(const char *__restrict, ...)' <FunctionToPointerDecay>
| `-DeclRefExpr 0x55fd1926c7b0 'int (const char *__restrict, ...)' lvalue Function 0x55fd192584c0 'printf' 'int (const char *__restrict, ...)'
|-ImplicitCastExpr 0x55fd1926c818 'const char *' <ArrayToPointerDecay>
| `-StringLiteral 0x55fd1926c760 'const char [20]' lvalue "buffer address=%p \n"
`-ImplicitCastExpr 0x55fd1926c830 'int *' <ArrayToPointerDecay>
  `-DeclRefExpr 0x55fd1926c790 'int [256]' lvalue Var 0x55fd1926c3f8 'buffer' 'int [256]'
FunctionPrinter is called:125times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:DMA_Read:33:5
CallExpr 0x55fd1926c908 'void'
|-ImplicitCastExpr 0x55fd1926c8f0 'void (*)(void *, int)' <FunctionToPointerDecay>
| `-DeclRefExpr 0x55fd1926c8d0 'void (void *, int)' lvalue Function 0x55fd1926a680 'DMA_Read' 'void (void *, int)'
|-ImplicitCastExpr 0x55fd1926c950 'void *' <BitCast>
| `-ImplicitCastExpr 0x55fd1926c938 'int *' <ArrayToPointerDecay>
|   `-DeclRefExpr 0x55fd1926c890 'int [256]' lvalue Var 0x55fd1926c3f8 'buffer' 'int [256]'
`-IntegerLiteral 0x55fd1926c8b0 'int' 256
FunctionPrinter is called:126times
/home/jshi19/llvm/wrongcode/loop-convert/simple-loops.cc:34:5
CallExpr 0x55fd1926c9e0 'void'
|-ImplicitCastExpr 0x55fd1926c9c8 'FUN_CALL':'void (*)(void *, int)' <LValueToRValue>
| `-DeclRefExpr 0x55fd1926c968 'FUN_CALL':'void (*)(void *, int)' lvalue Var 0x55fd1926c4b8 'fun_ptr' 'FUN_CALL':'void (*)(void *, int)'
|-ImplicitCastExpr 0x55fd1926ca28 'void *' <BitCast>
| `-ImplicitCastExpr 0x55fd1926ca10 'int *' <ArrayToPointerDecay>
|   `-DeclRefExpr 0x55fd1926c988 'int [256]' lvalue Var 0x55fd1926c3f8 'buffer' 'int [256]'
`-IntegerLiteral 0x55fd1926c9a8 'int' 1280

```

### Windows Build:
```
C:\steven\LLVM\llvm-project-fork\_build_debug>cmake ..\llvm -G "Visual Studio 15 2017" -A x64 -DCMAKE_VERBOSE_MAKEFILE=ON  -DCMAKE_BUILD_TYPE="Debug" -DLLVM_ENABLE_ASSERTIONS=ON -Thost=x64 -DLLVM_ENABLE_PROJECTS=clang;clang-tools-extra  -DCMAKE_INSTALL_PREFIX=C:\steven\LLVM\llvm-project-fork\_install_debug -DLLVM_ENABLE_Z3_SOLVER=OFF -DLLVM_TARGETS_TO_BUILD="X86"
```
click C:\steven\LLVM\llvm-project-fork\_build_debug\LLVM.sln and open the VS2017 to build the edk2-ast-parster target (Solution'LLVM'-->Clang executables-->edk2-ast-parster)
```
C:\steven\LLVM\llvm-project-fork\_build_debug>Debug\bin\edk2-ast-parser.exe C:\steven\LLVM\wrongcode\loop-convert\simple-loops.cc
```

