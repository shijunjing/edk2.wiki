Try to enable the CodeCompass for edk2: https://github.com/Ericsson/CodeCompass

### Try the Docker image:
https://github.com/Ericsson/CodeCompass/tree/master/docker

Set the docker proxy: https://docs.docker.com/config/daemon/systemd/#httphttps-proxy 
```
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo vim /etc/systemd/system/docker.service.d/http-proxy.conf
jshi19@ub2-uefi-b01:~$ cat /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://xxx:xxx@xxx-xxx.intel.com:xxx"
Environment="HTTPS_PROXY=http://xxx:xxx@xxx-xxx.intel.com:xxx"
```
Clone the CodeCompass repo:
```
jshi19@ub2-uefi-b01:~/CodeCompass$ git clone https://github.com/Ericsson/CodeCompass.git
jshi19@ub2-uefi-b01:~/CodeCompass$ cd CodeCompass
```
Add the proxy in the docker file:
```
jshi19@ub2-uefi-b01:~/CodeCompass/CodeCompass (master)$ git diff
diff --git a/docker/dev/Dockerfile b/docker/dev/Dockerfile
index 6d8c8da..94b41c7 100644
--- a/docker/dev/Dockerfile
+++ b/docker/dev/Dockerfile
@@ -6,7 +6,10 @@ FROM ubuntu:20.04
 ARG DEBIAN_FRONTEND=noninteractive

 # CodeCompass development dependencies.
-RUN set -x && apt-get update -qq \
+RUN set -x && \
+  export http_proxy=http://xxx-xxx.intel.com:xxx && \
+  export https_proxy=http://xxx-xxx.intel.com:xxx && \
+  apt-get update -qq \
   && apt-get -y install --no-install-recommends \
   cmake make \
   default-jdk \

```
Build the development environment image:
```
jshi19@ub2-uefi-b01:~/CodeCompass/CodeCompass (master)$ docker build -t codecompass:dev --file docker/dev/Dockerfile .
... ...
Successfully built 065dc218961f
Successfully tagged codecompass:dev

```
start the docker container from the image:
```
jshi19@ub2-uefi-b01:~$ docker run --rm -ti --env DATABASE=sqlite --env BUILD_TYPE=Release --volume ~/CodeCompass:/CodeCompass --volume ~/project:/projects/myproject -p 8001:8080 codecompass:dev /bin/bash
```
Build, install and test CodeCompass:
```
root@14d1a26dcc63:/# cd CodeCompass/CodeCompass/docker/dev/
root@14d1a26dcc63:/CodeCompass/CodeCompass/docker/dev# codecompass-build.sh -j16
root@14d1a26dcc63:/CodeCompass/CodeCompass/docker/dev# codecompass-build.sh install
root@14d1a26dcc63:/CodeCompass/CodeCompass/docker/dev# codecompass-build.sh test
... ...
Running tests...
Test project /CodeCompass/build
    Start 1: cppservice
1/2 Test #1: cppservice .......................   Passed    3.83 sec
    Start 2: cppparser
2/2 Test #2: cppparser ........................   Passed    2.68 sec

100% tests passed, 0 tests failed out of 2

Total Test time (real) =   6.51 sec
make: Leaving directory '/CodeCompass/build'
```
### Host machine directly build
Build ODB with g++-5 :
```
jshi19@ub2-uefi-b01:~/CodeCompass$ wget https://download.build2.org/0.13.0/build2-install-0.13.0.sh
jshi19@ub2-uefi-b01:~/CodeCompass$ sh build2-install-0.13.0.sh --cxx g++-5 /home/jshi19/CodeCompass/build2_install
```
Use the Build2 tool-chain to build the ODB compiler and libraries:
```
jshi19@ub2-uefi-b01:~/CodeCompass$ export PATH=/home/jshi19/CodeCompass/build2_install/bin:$PATH
```