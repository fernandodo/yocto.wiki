# 1. [Yocto Project Quick Build](https://docs.yoctoproject.org/brief-yoctoprojectqs/brief-yoctoprojectqs.html#yocto-project-quick-build)
- [x] [Build host packages](https://docs.yoctoproject.org/brief-yoctoprojectqs/brief-yoctoprojectqs.html#build-host-packages)
```
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm python3-subunit mesa-common-dev
```
- [x] [Use Git to clone poky](https://docs.yoctoproject.org/brief-yoctoprojectqs/brief-yoctoprojectqs.html#use-git-to-clone-poky)
```
$ git clone git://git.yoctoproject.org/poky
...
$ cd poky
$ git fetch --tags
$ git tag
...
```
For this example, check out the branch based on the yocto-3.2 release:
```
$ git checkout tags/yocto-3.2 -b my-yocto-3.2
```
- [x] Building Your Image
1. - [ ] Initialize the Build Environment:
```
$ cd ~/poky
$ source oe-init-build-env
```