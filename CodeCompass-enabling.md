Try to enable the CodeCompass for edk2: https://github.com/Ericsson/CodeCompass

### Try the Docker image:
https://github.com/Ericsson/CodeCompass/tree/master/docker

Set the docker proxy: https://docs.docker.com/config/daemon/systemd/#httphttps-proxy 
```
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo vim /etc/systemd/system/docker.service.d/http-proxy.conf
jshi19@ub2-uefi-b01:~$ cat /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://jshi19:xxx@xxx-xxx.intel.com:xxx"
Environment="HTTPS_PROXY=http://jshi19:xxx@xxx-xxx.intel.com:xxx"
```
Build the development environment image:
```
jshi19@ub2-uefi-b01:~/CodeCompass$ git clone https://github.com/Ericsson/CodeCompass.git
jshi19@ub2-uefi-b01:~/CodeCompass$ cd CodeCompass
jshi19@ub2-uefi-b01:~/CodeCompass/CodeCompass (master)$ docker build -t codecompass:dev --file docker/dev/Dockerfile .
... ...
+ apt-get update -qq
W: Failed to fetch http://archive.ubuntu.com/ubuntu/dists/focal/InRelease  Could not connect to archive.ubuntu.com:80 (91.189.88.142), connection timed out Could not connect to archive.ubuntu.com:80 (91.189.88.152), connection timed out
...
```

