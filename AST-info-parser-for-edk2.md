Edk2 AST parser based on Clang LibTooling and LibASTMatchers [https://github.com/shijunjing/edk2/wiki/Try-tutorial-for-building-tools-using-LibTooling-and-LibASTMatchers](https://github.com/shijunjing/edk2/wiki/Try-tutorial-for-building-tools-using-LibTooling-and-LibASTMatchers)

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
/usr/include/x86_64-linux-gnu/bits/libio.h:__underflow:389:12
FunctionPrinter is called:2times
/usr/include/x86_64-linux-gnu/bits/libio.h:__uflow:390:12
FunctionPrinter is called:3times
/usr/include/x86_64-linux-gnu/bits/libio.h:__overflow:391:12
FunctionPrinter is called:4times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_getc:433:12
FunctionPrinter is called:5times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_putc:434:12
FunctionPrinter is called:6times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_feof:435:12
FunctionPrinter is called:7times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_ferror:436:12
FunctionPrinter is called:8times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_peekc_locked:438:12
FunctionPrinter is called:9times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_flockfile:444:13
FunctionPrinter is called:10times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_funlockfile:445:13
FunctionPrinter is called:11times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_ftrylockfile:446:12
FunctionPrinter is called:12times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_vfscanf:462:12
FunctionPrinter is called:13times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_vfprintf:464:12
FunctionPrinter is called:14times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_padn:466:20
FunctionPrinter is called:15times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_sgetn:467:19
FunctionPrinter is called:16times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_seekoff:469:20
FunctionPrinter is called:17times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_seekpos:470:20
FunctionPrinter is called:18times
/usr/include/x86_64-linux-gnu/bits/libio.h:_IO_free_backup_area:472:13
FunctionPrinter is called:19times
/usr/include/stdio.h:remove:144:12
FunctionPrinter is called:20times
/usr/include/stdio.h:rename:146:12
FunctionPrinter is called:21times
/usr/include/stdio.h:renameat:150:12
FunctionPrinter is called:22times
/usr/include/stdio.h:tmpfile:159:14
FunctionPrinter is called:23times
/usr/include/stdio.h:tmpfile64:169:14
FunctionPrinter is called:24times
/usr/include/stdio.h:tmpnam:173:14
FunctionPrinter is called:25times
/usr/include/stdio.h:tmpnam_r:178:14
FunctionPrinter is called:26times
/usr/include/stdio.h:tempnam:190:14
FunctionPrinter is called:27times
/usr/include/stdio.h:fclose:199:12
FunctionPrinter is called:28times
/usr/include/stdio.h:fflush:204:12
FunctionPrinter is called:29times
/usr/include/stdio.h:fflush_unlocked:213:12
FunctionPrinter is called:30times
/usr/include/stdio.h:fcloseall:223:12
FunctionPrinter is called:31times
/usr/include/stdio.h:fopen:232:14
FunctionPrinter is called:32times
/usr/include/stdio.h:freopen:238:14
FunctionPrinter is called:33times
/usr/include/stdio.h:fopen64:256:14
FunctionPrinter is called:34times
/usr/include/stdio.h:freopen64:258:14
FunctionPrinter is called:35times
/usr/include/stdio.h:fdopen:265:14
FunctionPrinter is called:36times
/usr/include/stdio.h:fopencookie:271:14
FunctionPrinter is called:37times
/usr/include/stdio.h:fmemopen:278:14
FunctionPrinter is called:38times
/usr/include/stdio.h:open_memstream:284:14
FunctionPrinter is called:39times
/usr/include/stdio.h:setbuf:290:13
FunctionPrinter is called:40times
/usr/include/stdio.h:setvbuf:294:12
FunctionPrinter is called:41times
/usr/include/stdio.h:setbuffer:300:13
FunctionPrinter is called:42times
/usr/include/stdio.h:setlinebuf:304:13
FunctionPrinter is called:43times
/usr/include/stdio.h:fprintf:312:12
FunctionPrinter is called:44times
/usr/include/stdio.h:printf:318:12
FunctionPrinter is called:45times
/usr/include/stdio.h:sprintf:320:12
FunctionPrinter is called:46times
/usr/include/stdio.h:vfprintf:327:12
FunctionPrinter is called:47times
/usr/include/stdio.h:vprintf:333:12
FunctionPrinter is called:48times
/usr/include/stdio.h:vsprintf:335:12
FunctionPrinter is called:49times
/usr/include/stdio.h:snprintf:340:12
FunctionPrinter is called:50times
/usr/include/stdio.h:vsnprintf:344:12
FunctionPrinter is called:51times
/usr/include/stdio.h:vasprintf:352:12
FunctionPrinter is called:52times
/usr/include/stdio.h:__asprintf:355:12
FunctionPrinter is called:53times
/usr/include/stdio.h:asprintf:358:12
FunctionPrinter is called:54times
/usr/include/stdio.h:vdprintf:365:12
FunctionPrinter is called:55times
/usr/include/stdio.h:dprintf:368:12
FunctionPrinter is called:56times
/usr/include/stdio.h:fscanf:377:12
FunctionPrinter is called:57times
/usr/include/stdio.h:scanf:383:12
FunctionPrinter is called:58times
/usr/include/stdio.h:sscanf:385:12
FunctionPrinter is called:59times
/usr/include/stdio.h:vfscanf:420:12
FunctionPrinter is called:60times
/usr/include/stdio.h:vscanf:428:12
FunctionPrinter is called:61times
/usr/include/stdio.h:vsscanf:432:12
FunctionPrinter is called:62times
/usr/include/stdio.h:fgetc:477:12
FunctionPrinter is called:63times
/usr/include/stdio.h:getc:478:12
FunctionPrinter is called:64times
/usr/include/stdio.h:getchar:484:12
FunctionPrinter is called:65times
/usr/include/stdio.h:getc_unlocked:495:12
FunctionPrinter is called:66times
/usr/include/stdio.h:getchar_unlocked:496:12
FunctionPrinter is called:67times
/usr/include/stdio.h:fgetc_unlocked:506:12
FunctionPrinter is called:68times
/usr/include/stdio.h:fputc:517:12
FunctionPrinter is called:69times
/usr/include/stdio.h:putc:518:12
FunctionPrinter is called:70times
/usr/include/stdio.h:putchar:524:12
FunctionPrinter is called:71times
/usr/include/stdio.h:fputc_unlocked:537:12
FunctionPrinter is called:72times
/usr/include/stdio.h:putc_unlocked:545:12
FunctionPrinter is called:73times
/usr/include/stdio.h:putchar_unlocked:546:12
FunctionPrinter is called:74times
/usr/include/stdio.h:getw:553:12
FunctionPrinter is called:75times
/usr/include/stdio.h:putw:556:12
FunctionPrinter is called:76times
/usr/include/stdio.h:fgets:564:14
FunctionPrinter is called:77times
/usr/include/stdio.h:fgets_unlocked:587:14
FunctionPrinter is called:78times
/usr/include/stdio.h:__getdelim:603:20
FunctionPrinter is called:79times
/usr/include/stdio.h:getdelim:606:20
FunctionPrinter is called:80times
/usr/include/stdio.h:getline:616:20
FunctionPrinter is called:81times
/usr/include/stdio.h:fputs:626:12
FunctionPrinter is called:82times
/usr/include/stdio.h:puts:632:12
FunctionPrinter is called:83times
/usr/include/stdio.h:ungetc:639:12
FunctionPrinter is called:84times
/usr/include/stdio.h:fread:646:15
FunctionPrinter is called:85times
/usr/include/stdio.h:fwrite:652:15
FunctionPrinter is called:86times
/usr/include/stdio.h:fputs_unlocked:662:12
FunctionPrinter is called:87times
/usr/include/stdio.h:fread_unlocked:673:15
FunctionPrinter is called:88times
/usr/include/stdio.h:fwrite_unlocked:675:15
FunctionPrinter is called:89times
/usr/include/stdio.h:fseek:684:12
FunctionPrinter is called:90times
/usr/include/stdio.h:ftell:689:17
FunctionPrinter is called:91times
/usr/include/stdio.h:rewind:694:13
FunctionPrinter is called:92times
/usr/include/stdio.h:fseeko:707:12
FunctionPrinter is called:93times
/usr/include/stdio.h:ftello:712:16
FunctionPrinter is called:94times
/usr/include/stdio.h:fgetpos:731:12
FunctionPrinter is called:95times
/usr/include/stdio.h:fsetpos:736:12
FunctionPrinter is called:96times
/usr/include/stdio.h:fseeko64:750:12
FunctionPrinter is called:97times
/usr/include/stdio.h:ftello64:751:18
FunctionPrinter is called:98times
/usr/include/stdio.h:fgetpos64:752:12
FunctionPrinter is called:99times
/usr/include/stdio.h:fsetpos64:753:12
FunctionPrinter is called:100times
/usr/include/stdio.h:clearerr:757:13
FunctionPrinter is called:101times
/usr/include/stdio.h:feof:759:12
FunctionPrinter is called:102times
/usr/include/stdio.h:ferror:761:12
FunctionPrinter is called:103times
/usr/include/stdio.h:clearerr_unlocked:765:13
FunctionPrinter is called:104times
/usr/include/stdio.h:feof_unlocked:766:12
FunctionPrinter is called:105times
/usr/include/stdio.h:ferror_unlocked:767:12
FunctionPrinter is called:106times
/usr/include/stdio.h:perror:775:13
FunctionPrinter is called:107times
/usr/include/stdio.h:fileno:786:12
FunctionPrinter is called:108times
/usr/include/stdio.h:fileno_unlocked:791:12
FunctionPrinter is called:109times
/usr/include/stdio.h:popen:800:14
FunctionPrinter is called:110times
/usr/include/stdio.h:pclose:806:12
FunctionPrinter is called:111times
/usr/include/stdio.h:ctermid:812:14
FunctionPrinter is called:112times
/usr/include/stdio.h:cuserid:818:14
FunctionPrinter is called:113times
/usr/include/stdio.h:obstack_printf:826:12
FunctionPrinter is called:114times
/usr/include/stdio.h:obstack_vprintf:829:12
FunctionPrinter is called:115times
/usr/include/stdio.h:flockfile:840:13
FunctionPrinter is called:116times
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


