## Get and build QEMU source code
1. Get QEMU source code with git.
```
git clone git@github.com:qemu/qemu.git
cd qemu
```
2. Configure QEMU source code. There is a number of option you can use in QEMU. If you want to see more, <https://github.com/kwony/Ultimate-QEMU/wiki/QEMU-config-options>
```
./configre --target-list=x86_64-softmmu --enable-debug --enable-vnc
```
3. Build QEMU and install binaries to /system
```
make -j8
sudo make install
```