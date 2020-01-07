### Two projects for EmulatorPkg built by VS2015 and CLANGPDB 
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/Two_Projects.jpg)

### EmulatorPkg_VS2015
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_VS2015.jpg)
### EmulatorPkg_CLANGPDB
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_CLANGPDB.jpg)
 
### Steps to create the VS solution and projects
* Create a Blank solution firstly and then add two Makefile Projects as below. Select File-->New-->Project..
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/Create_Makefile_Project.jpg)
* Right click the Project and select the Properties to open the Project Property Pages menu, then select Configuration Properties-->NMake.
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_CLANGPDB_project_property_NMake.jpg)
* Add the commands in the Build Command Line, Clean Command Line and ReBuild All Command Line as below:
```
cd /D C:\steven\edk2
call edksetup.bat
set CLANG_HOST_BIN=n
set CLANG_BIN=C:\Program Files\LLVM\bin\
build -p EmulatorPkg\EmulatorPkg.dsc -a X64 -DWIN_HOST_BUILD=TRUE -t CLANGPDB
```
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_CLANGPDB_project_property_NMake_BuildCommandLine.jpg)
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_CLANGPDB_project_property_NMake_CleanCommandLine.jpg)
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_CLANGPDB_project_property_NMake_ReBuildAllCommandLine.jpg)
* Add the Command and Working Directory in the Debugging page:
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/EmulatorPkg_CLANGPDB_project_property_Debugging.jpg)
* Right click the Solution property and un-select the Build option to debug without build. Solution-->Property-->Configuration Properties-->Configuration-->Project-->Unselect Build option
![](https://github.com/shijunjing/WikiDoc/blob/master/Vs_EmulatorPkg/debug_without_build.jpg)

### reference
https://weekly-geekly.github.io/articles/338264/index.html
