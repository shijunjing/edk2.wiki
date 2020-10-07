
### Download the CodeQL CLI tool package
https://help.semmle.com/codeql/codeql-cli/procedures/get-started.html

### Generate the CodeQL database
* CLANGPDB database:
```
C:\Project\edk2git\edk2-fork>C:\Project\CodeQL\CLI\codeql\codeql.exe database create db_CLANGPDB --language=cpp --command="build -p OvmfPkg\OvmfPkgIa32X64.dsc -a IA32 -a X64 -t CLANGPDB -n 1"
```
* MSVS database:
```
C:\Project\edk2git\edk2-fork>C:\Project\CodeQL\CLI\codeql\codeql.exe database create db_VS2015x86 --language=cpp --command="build -p OvmfPkg\OvmfPkgIa32X64.dsc -a IA32 -a X64 -t VS2015x86 -n 1"
```