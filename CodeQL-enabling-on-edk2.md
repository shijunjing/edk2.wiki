
### Download the CodeQL CLI tool package
https://help.semmle.com/codeql/codeql-cli/procedures/get-started.html

### Generate the CodeQL database
```
C:\Project\edk2git\edk2-fork>C:\Project\CodeQL\codeql\codeql.exe database create codeql_db_clangpdb --language=cpp --command="build -p OvmfPkg\OvmfPkgIa32X64.dsc -a IA32 -a X64 -t CLANGPDB -n 1"
```
