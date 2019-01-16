# Windows, based on clcache: https://github.com/frerich/clcache. 20+% build performance improved directly.
Fit for both individual and CI (continue integration) build usage scenario
## Generating an clcache executable via PyInstaller

1. Install python3.7 32bits
   if you already installed python3.7 in before, check it in C:\Users\xxx\AppData\Local\Programs\Python\Python37-32
   try py in command: >py   
   Python 3.7.1 (v3.7.1:260ec2c36a, Oct 20 2018, 14:05:16) [MSC v.1915 32 bit (Intel)] on win32
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
   set python3.7 in your default path 
   * >path=C:\Users\jshi19\AppData\Local\Programs\Python\Python37-32;C:\Users\jshi19\AppData\Local\Programs\Python\Python37-32\Scripts;%path%

2. git clone the clcache code from https://github.com/shijunjing/clcache.git and checkout edk2 branch: >git checkout edk2
3. Install the pyinstaller and clcache lib

    * py -m pip install pyinstaller

4. go to the clcache pyinstaller folder and create the clcache_main.exe with pyinstaller. Below is my side example:
    * D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller>py -m pip uninstall clcache
    * D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller>py -m pip install d:\Project\Edk2Git\workspace\clcache-fork\
    * remove __pycache__, build and dist folders in D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller if have
    * D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller>py -m PyInstaller clcache_main.py    (one folder, fast)
    * D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller>py -m PyInstaller clcache_main.py --onefile  (one file, slow)

* Note that on Windows at least the module name is case-sensitive (uppercase 'P' and 'I').
* Note: The --onefile argument to PyInstaller will make it generate a single monolithic executable file which is very convenient, but also slows things down. See the Caveats wiki page ([Caveats wiki page ](https://github.com/frerich/clcache/wiki/Caveats#slow-performance-when-using-a-clcache-executable-built-via-pyinstaller)) for some further discussion

5. You should see the clcache_main.exe generated in in clcache\pyinstaller\dist\clcache_main\clcache_main.exe:

   D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller\dist\clcache_main\clcache_main.exe

6. Change the clcache_main.exe name to cl.exe

   D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller\dist\clcache_main>move clcache_main.exe cl.exe

7. Change the cl.exe to cl.ori.exe in below VS2015 installation folders:
   C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin
   C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin\x86_amd64

8. copy all files in the D:\Project\Edk2Git\workspace\clcache-fork\pyinstaller\dist\clcache_main to above VS2015 two folders.

9. Add two CLCACHE_CL.ini in above VS2015 two folders, with real compiler cl.ori.exe path. 

   C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin\CLCACHE_CL.ini
*    [CL_PATH]
*    cl_path =C:\Program Files (x86)\Microsoft Visual Studio 14.0\Vc\bin\cl.ori.exe

   C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin\x86_amd64\CLCACHE_CL.ini
*    [CL_PATH]
*    cl_path =C:\Program Files (x86)\Microsoft Visual Studio 14.0\Vc\bin\x86_amd64\cl.ori.exe

10. set CLCACHE_DIR=C:\CLCACHE_DIR to change clcache folder path. Details see below issue:
[https://github.com/frerich/clcache/issues/342](https://github.com/frerich/clcache/issues/342)

# Build edk2
1. Update edk2 VS2015x86 toolchain to replance the /Zi with /Z7 debug flag. Detail see [https://github.com/frerich/clcache/issues/30](https://github.com/frerich/clcache/issues/30). 
Please note this change has no any impact to edk2 module level PDB file generation, and we still can get the exactly same PDB debug file for a xxx.efi. The /Z7 only impact intermediate obj files level PDB files, which is usually one PDB file per obj folder.

* diff --git a/BaseTools/Conf/tools_def.template b/BaseTools/Conf/tools_def.template
* index 2bd0982872..3c25bfc5b2 100755
* --- a/BaseTools/Conf/tools_def.template
* +++ b/BaseTools/Conf/tools_def.template
* @@ -3525,13 +3525,13 @@ NOOPT_VS2015xASL_X64_DLINK_FLAGS    = /NOLOGO /NODEFAULTLIB /IGNORE:4001 /OPT:RE

* -  DEBUG_VS2015x86_IA32_CC_FLAGS    = /nologo /arch:IA32 /c /WX /GS- /W4 /Gs32768 /D UNICODE /O1b2 /GL /FIAutoGen.h /EHs-c- /GR- /GF /Gy /Zi /Gm /Gw
* +  DEBUG_VS2015x86_IA32_CC_FLAGS    = /nologo /arch:IA32 /c /WX /GS- /W4 /Gs32768 /D UNICODE /O1b2 /GL /FIAutoGen.h /EHs-c- /GR- /GF /Gy /Z7 /Gw^M

* -NOOPT_VS2015x86_IA32_CC_FLAGS      = /nologo /arch:IA32 /c /WX /GS- /W4 /Gs32768 /D UNICODE /FIAutoGen.h /EHs-c- /GR- /GF /Gy /Zi /Gm /Od
* +NOOPT_VS2015x86_IA32_CC_FLAGS      = /nologo /arch:IA32 /c /WX /GS- /W4 /Gs32768 /D UNICODE /FIAutoGen.h /EHs-c- /GR- /GF /Gy /Z7 /Od^M

* -  DEBUG_VS2015x86_IA32_ASM_FLAGS   = /nologo /c /WX /W3 /Cx /coff /Zd /Zi
* +  DEBUG_VS2015x86_IA32_ASM_FLAGS   = /nologo /c /WX /W3 /Cx /coff /Zd /Z7^M

* -NOOPT_VS2015x86_IA32_ASM_FLAGS     = /nologo /c /WX /W3 /Cx /coff /Zd /Zi
* +NOOPT_VS2015x86_IA32_ASM_FLAGS     = /nologo /c /WX /W3 /Cx /coff /Zd /Z7^M


* -  DEBUG_VS2015x86_X64_CC_FLAGS     = /nologo /c /WX /GS- /W4 /Gs32768 /D UNICODE /O1b2s /GL /Gy /FIAutoGen.h /EHs-c- /GR- /GF /Zi /Gm /Gw
* +  DEBUG_VS2015x86_X64_CC_FLAGS     = /nologo /c /WX /GS- /W4 /Gs32768 /D UNICODE /O1b2s /GL /Gy /FIAutoGen.h /EHs-c- /GR- /GF /Z7 /Gw^M

* -NOOPT_VS2015x86_X64_CC_FLAGS       = /nologo /c /WX /GS- /W4 /Gs32768 /D UNICODE /Gy /FIAutoGen.h /EHs-c- /GR- /GF /Zi /Gm /Od
* +NOOPT_VS2015x86_X64_CC_FLAGS       = /nologo /c /WX /GS- /W4 /Gs32768 /D UNICODE /Gy /FIAutoGen.h /EHs-c- /GR- /GF /Z7 /Od^M

* -  DEBUG_VS2015x86_X64_ASM_FLAGS    = /nologo /c /WX /W3 /Cx /Zd /Zi
* +  DEBUG_VS2015x86_X64_ASM_FLAGS    = /nologo /c /WX /W3 /Cx /Zd /Z7^M

* -NOOPT_VS2015x86_X64_ASM_FLAGS      = /nologo /c /WX /W3 /Cx /Zd /Zi
* +NOOPT_VS2015x86_X64_ASM_FLAGS      = /nologo /c /WX /W3 /Cx /Zd /Z7^M

2. Launch "Developer Command Prompt for VS2015" and apply the new tools_def configure:
    * c:\workspace\edk2>edksetup.bat Reconfig
    * c:\workspace\edk2>edksetup.bat --NT32

3. Prepend the clcache cl.exe path to the PATH environment
    * c:\workspace\edk2>path=C:\workspace\clcache\pyinstaller\dist\clcache_main\;%path%

4. clear statistics of the clcache cl.exe, and show the statistics result
    * c:\workspace\edk2>cl -z
        * Statistics reset

    * c:\workspace\edk2>cl -s
        * clcache statistics:
        *    current cache dir         : Disk cache at C:\Users\sys_syscafhost\clcache
        *    cache size                : 1,378,020 bytes
        *    maximum cache size        : 1,073,741,824 bytes
        *    cache entries             : 155
        *    cache hits                : 0
        *    cache misses
        *     total                      : 0
        *     evicted                    : 0
        *     header changed             : 0
        *     source changed             : 0
        *   passed to real compiler
        *     called w/ invalid argument : 0
        *     called for preprocessing   : 0
        *     called for linking         : 0
        *     called for external debug  : 0
        *     called w/o source          : 0
        *     called w/ multiple sources : 0
        *     called w/ PCH              : 0

5. Build the Nt32 IA32 RELEASE platform to create the cache firstly: 
    * c:\workspace\edk2>build -t VS2015x86 -p Nt32Pkg\Nt32Pkg.dsc -a IA32 -b RELEASE -n 0 -y report.txt
        * Build total time: 00:03:04

    * c:\workspace\edk2>cl -s
        * clcache statistics:
        *   current cache dir         : Disk cache at C:\Users\sys_syscafhost\clcache
        *   cache size                : 90,491,148 bytes
        *   maximum cache size        : 1,073,741,824 bytes
        *   cache entries             : 1338
        *   cache hits                : 155
        *   cache misses
        *     total                      : 1183
        *     evicted                    : 0
        *     header changed             : 0
        *     source changed             : 1183
        *   passed to real compiler
        *     called w/ invalid argument : 0
        *     called for preprocessing   : 48
        *     called for linking         : 0
        *     called for external debug  : 4
        *     called w/o source          : 0
        *     called w/ multiple sources : 0
        *     called w/ PCH              : 0

6. Clean build the Nt32 IA32 RELEASE platform again: 
    * c:\workspace\edk2>rmdir /s /q Build
    * c:\workspace\edk2>build -t VS2015x86 -p Nt32Pkg\Nt32Pkg.dsc -a IA32 -b RELEASE -n 0 -y report.txt
        * Build total time: 00:02:13

    * c:\workspace\edk2>cl -s
        * clcache statistics:
        *   current cache dir         : Disk cache at C:\Users\sys_syscafhost\clcache
        *   cache size                : 90,491,148 bytes
        *   maximum cache size        : 1,073,741,824 bytes
        *   cache entries             : 1338
        *   cache hits                : 1493
        *   cache misses
        *     total                      : 1183
        *     evicted                    : 0
        *     header changed             : 0
        *     source changed             : 1183
        *   passed to real compiler
        *     called w/ invalid argument : 0
        *     called for preprocessing   : 96
        *     called for linking         : 0
        *     called for external debug  : 8
        *     called w/o source          : 0
        *     called w/ multiple sources : 0
        *     called w/ PCH              : 0

7. Disable the clcache and clean build Nt32 IA32 RELEASE platform again:
    * c:\workspace\edk2>set CLCACHE_DISABLE=1
    * c:\workspace\edk2>rmdir /s /q Build
    * c:\workspace\edk2>build -t VS2015x86 -p Nt32Pkg\Nt32Pkg.dsc -a IA32 -b RELEASE -n 7 -y report.txt
        * Build total time: 00:02:50

### Note:
**The step 7 build is the base line, which is normal clean build actually.**

**The step 5 clcache initial build need more time than the step 7 build because of the cache create.**

**The step 6 build is the accelerated build.**

**So, for the Nt32 IA32 RELEASE default clean build, the clcache can improve build performance by (00:02:50 - 00:02:13)/(00:02:50) = 21.7%**

## OVMF platform build with clcache

1. Enable the clcache, and do initial build to create the OVMF cache.
2. Enable the clcache, do the clean build again:
    * c:\workspace\edk2>set CLCACHE_DISABLE=
    * c:\workspace\edk2>rmdir /s /q Build
    * c:\workspace\edk2>build -t VS2015x86 -a IA32 -b RELEASE -n 7 -y report.txt -p OvmfPkg\OvmfPkgIa32.dsc -DDEBUG_ON_SERIAL_PORT -DSMM_REQUIRE=TRUE -DSECURE_BOOT_ENABLE=TRUE -DNETWORK_IP6_ENABLE=TRUE -DHTTP_BOOT_ENABLE=TRUE -DTLS_ENABLE=TRUE -DTPM2_ENABLE
        * Build total time: 00:02:42

3. Disable the clcache, do the clean build again:
    * c:\workspace\edk2>set CLCACHE_DISABLE=1
    * c:\workspace\edk2>rmdir /s /q Build
    * c:\workspace\edk2>build -t VS2015x86 -a IA32 -b RELEASE -n 7 -y report.txt -p OvmfPkg\OvmfPkgIa32.dsc -DDEBUG_ON_SERIAL_PORT -DSMM_REQUIRE=TRUE -DSECURE_BOOT_ENABLE=TRUE -DNETWORK_IP6_ENABLE=TRUE -DHTTP_BOOT_ENABLE=TRUE -DTLS_ENABLE=TRUE -DTPM2_ENABLE
        * Build total time: 00:03:32

**So, for the OVMF platform clean build, the clcache can improve build performance by (00:03:32 - 00:02:42)/(00:03:32) = 23.5%**

## Integrate the clcache executable into edk2 Nt32 VS2017 build (Only support IA32+RELEASE or X64+RELEASE build option for now, see details in limitation)
1. Change your MSVS build toolchain cl.exe to the new cl.exe generated in above. Below is my example
    * --- a/BaseTools/Conf/tools_def.template
    * +++ b/BaseTools/Conf/tools_def.template
    * @@ -3779,15 +3779,15 @@ NOOPT_VS2015x86xASL_X64_DLINK_FLAGS    = /NOLOGO /NODEFAULTLIB /IGNORE:4001 /OPT
    *  ##################
    *   IA32 definitions
    *  ##################
    * -*_VS2017_IA32_CC_PATH      = DEF(VS2017_BIN_IA32)\cl.exe
    * -*_VS2017_IA32_VFRPP_PATH   = DEF(VS2017_BIN_IA32)\cl.exe
    * -*_VS2017_IA32_ASLCC_PATH   = DEF(VS2017_BIN_IA32)\cl.exe
    * -*_VS2017_IA32_ASLPP_PATH   = DEF(VS2017_BIN_IA32)\cl.exe
    * +*_VS2017_IA32_CC_PATH      = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_IA32_VFRPP_PATH   = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_IA32_ASLCC_PATH   = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_IA32_ASLPP_PATH   = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    *  *_VS2017_IA32_SLINK_PATH   = DEF(VS2017_BIN_IA32)\lib.exe
    *  *_VS2017_IA32_DLINK_PATH   = DEF(VS2017_BIN_IA32)\link.exe
    *  *_VS2017_IA32_ASLDLINK_PATH= DEF(VS2017_BIN_IA32)\link.exe
    * -*_VS2017_IA32_APP_PATH     = DEF(VS2017_BIN_IA32)\cl.exe
    * -*_VS2017_IA32_PP_PATH      = DEF(VS2017_BIN_IA32)\cl.exe
    * +*_VS2017_IA32_APP_PATH     = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_IA32_PP_PATH      = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    *  *_VS2017_IA32_ASM_PATH     = DEF(VS2017_BIN_IA32)\ml.exe

    *        *_VS2017_IA32_MAKE_FLAGS  = /nologo
    * @@ -3810,12 +3810,12 @@ NOOPT_VS2017_IA32_DLINK_FLAGS   = /NOLOGO /NODEFAULTLIB /IGNORE:4001 /OPT:REF /O
    *  ##################
    *   X64 definitions
    *  ##################
    * -*_VS2017_X64_CC_PATH       = DEF(VS2017_BIN_X64)\cl.exe
    * -*_VS2017_X64_PP_PATH       = DEF(VS2017_BIN_X64)\cl.exe
    * -*_VS2017_X64_APP_PATH      = DEF(VS2017_BIN_X64)\cl.exe
    * -*_VS2017_X64_VFRPP_PATH    = DEF(VS2017_BIN_X64)\cl.exe
    * -*_VS2017_X64_ASLCC_PATH    = DEF(VS2017_BIN_X64)\cl.exe
    * -*_VS2017_X64_ASLPP_PATH    = DEF(VS2017_BIN_X64)\cl.exe
    * +*_VS2017_X64_CC_PATH       = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_X64_PP_PATH       = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_X64_APP_PATH      = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_X64_VFRPP_PATH    = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_X64_ASLCC_PATH    = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    * +*_VS2017_X64_ASLPP_PATH    = C:\workspace\clcache\pyinstaller\dist\clcache_main\cl.exe
    *  *_VS2017_X64_ASM_PATH      = DEF(VS2017_BIN_X64)\ml64.exe
    *  *_VS2017_X64_SLINK_PATH    = DEF(VS2017_BIN_X64)\lib.exe
    *  *_VS2017_X64_DLINK_PATH    = DEF(VS2017_BIN_X64)\link.exe

2. Launch "x64 Native Tools Command Prompt for VS2017" and build as below 
    * c:\workspace\edk2>path=C:\workspace\clcache\pyinstaller\dist\clcache_main\;%path%
    * c:\workspace\edk2>edksetup.bat Reconfig
    * c:\workspace\edk2>edksetup.bat --NT32
    * c:\workspace\edk2>set CLCACHE_CL=c:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\VC\Tools\MSVC\14.16.27023\bin\Hostx64\x64\cl.exe
    * c:\workspace\edk2>rmdir /s /q Build
    * c:\workspace\edk2>build -t VS2017 -p Nt32Pkg\Nt32Pkg.dsc -a X64 -b RELEASE -n 0 -y report.txt
    * c:\workspace\edk2>set CLCACHE_CL=c:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\VC\Tools\MSVC\14.16.27023\bin\Hostx64\x86\cl.exe
    * c:\workspace\edk2>rmdir /s /q Build
    * c:\workspace\edk2>build -t VS2017 -p Nt32Pkg\Nt32Pkg.dsc -a IA32 -b RELEASE -n 0 -y report.txt

## Current clcache limitations for edk2 build
1. clcache assume only one arch cl.exe compiler is used in build, e.g. either x64\cl.exe or x86\cl.exe.
But edk2 might use both arch cl.exe. e.g OvmfPkgIa32X64.dsc platform. 
Have customized the clcache to support a configure file in the same folder of clcache executable binary to specify the real cl path. 

2. clcache does not support generate PDB. Blow is the required command line rules(see clcache README). You can see these rules in the clcache readme. For now, we cannot support DEBUG and NOOPT build targets.
*     The /link switch must not be present
*     The /c switch must be present
*     The /Zi switch must not be present (/Z7 is okay though)
https://msdn.microsoft.com/en-us/library/958x11bc.aspx
Will update the edk2 build file tools_def.template to replace the /Zi with /Z7. See the step 1 in Build edk2.

## Future possible work
1. Look for distcc like tool for windows and combine clcache+ windows version distcc
