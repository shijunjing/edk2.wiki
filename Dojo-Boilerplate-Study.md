Study the Dojo Boilerplate (https://github.com/csnover/dojo-boilerplate) because the CodeCompass (https://github.com/Ericsson/CodeCompass) use it as the web GUI framework.
### Download the Dojo Boilerplate
Meet the git: proxy problem when clone project
```
jshi19@ub2-uefi-b01:~/ci/dojo$ git clone https://github.com/csnover/dojo-boilerplate.git --recursive
...
Cloning into '/home/jshi19/ci/dojo/dojo-boilerplate/src/util/less'...
fatal: unable to connect to github.com:
github.com[0: 13.250.177.223]: errno=Connection timed out

fatal: clone of 'git://github.com/cloudhead/less.js.git' into submodule path '/home/jshi19/ci/dojo/dojo-boilerplate/src/util/less' failed
Failed to clone 'less'. 
```
Need change the "git:" in "url = git://github.com/cloudhead/less.js.git" to "https:" as "url = https://github.com/cloudhead/less.js.git"
```
jshi19@ub2-uefi-b01:~/ci/dojo$ vim dojo-boilerplate/src/util/.gitmodules
change the "git:" in "url = git://github.com/cloudhead/less.js.git" to "https:" as "url = https://github.com/cloudhead/less.js.git"
```
Sync and update the submodules again
```
jshi19@ub2-uefi-b01:~/ci/dojo/dojo-boilerplate$ git submodule sync --recursive
jshi19@ub2-uefi-b01:~/ci/dojo/dojo-boilerplate$ git submodule update --recursive
```
