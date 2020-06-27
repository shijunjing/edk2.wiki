Evaluate the CppDepend metrics tool: https://www.cppdepend.com/ 

### Get your 14-day free CppDepend trial Today!
https://www.cppdepend.com/protected/CppDepend2020.1.zip


### Use Build Monitor to collect build commands
* Follow the doc steps: https://www.cppdepend.com/BuildMonitor to generate the "build file specification"
```
C:\steven\edk2>C:\steven\Metrics\CppDepend\CppDepend2020.1\BuildMonitor64.exe -o OvmfPkgIa32X64.dsc.UsbKbDxe.VS2015x86.IA32.X64.build build -p OvmfPkg\OvmfPkgIa32X64.dsc -t VS2015x86 -a IA32 -a X64 -m MdeModulePkg\Bus\Usb\UsbKbDxe\UsbKbDxe.inf
```
* Create new CppDepend project:

![](https://github.com/shijunjing/WikiDoc/blob/master/CppDepend/NewProject.jpg)

* Set the CppDepend output dir:

![](https://github.com/shijunjing/WikiDoc/blob/master/CppDepend/OutputDir.jpg)

* Add build spec as OvmfPkgIa32X64.dsc.UsbKbDxe.VS2015x86.IA32.X64.build

![](https://github.com/shijunjing/WikiDoc/blob/master/CppDepend/AddBuildSpec.jpg)

* Click "Run Full Analysis and Build Report"