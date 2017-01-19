Download and extract Maxon EPOS library for Linux. At the time of writing this guide, the latest version is 6.1.1.0:

```console
user@pc:~$ wget http://www.maxonmotor.com/medias/sys_master/root/8823917543454/EPOS-Linux-Library-En.zip
user@pc:~$ unzip EPOS-Linux-Library-En.zip
```

Install the library and its header file on the PC, within the ARM sysroot:

```console
user@pc:~$ sudo cp EPOS_Linux_Library/lib/armv7hf/libEposCmd.so.6.1.1.0 /usr/arm-linux-gnueabihf/lib/
user@pc:~$ sudo cp EPOS_Linux_Library/include/Definitions.h /usr/arm-linux-gnueabihf/include/
user@pc:~$ cd /usr/arm-linux-gnueabihf/lib
user@pc:/usr/arm-linux-gnueabihf/lib$ sudo ln -s libEposCmd.so.6.1.1.0 libEposCmd.so.6
user@pc:/usr/arm-linux-gnueabihf/lib$ sudo ln -s libEposCmd.so.6 libEposCmd.so
```

Copy the library to the BeagleBone and install it:

```console
user@pc:/usr/arm-linux-gnueabihf/lib$ cd
user@pc:~$ scp EPOS_Linux_Library/lib/armv7hf/libEposCmd.so.6.1.1.0 debian@192.168.7.2:/home/debian/
user@pc:~$ scp EPOS_Linux_Library/misc/99-ftdi.rules debian@192.168.7.2:/home/debian/
user@pc:~$ ssh debian@192.168.7.2

debian@beaglebone:~$ sudo mv 99-ftdi.rules /etc/udev/rules.d/
debian@beaglebone:~$ chmod 644 /etc/udev/rules.d/99-ftdi.rules
debian@beaglebone:~$ sudo chown root:root /etc/udev/rules.d/99-ftdi.rules
debian@beaglebone:~$ sudo service udev restart
debian@beaglebone:~$ sudo mv libEposCmd.so.6.1.1.0 /usr/lib/arm-linux-gnueabihf
debian@beaglebone:~$ cd /usr/lib/arm-linux-gnueabihf
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo chown root:root libEposCmd.so.6.1.1.0
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo ln -s libEposCmd.so.6.1.1.0 libEposCmd.so.6
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo ln -s libEposCmd.so.6 libEposCmd.so
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ exit
```

Once everything has been properly installed, the EPOS files can be deleted from the home directory:

```console
user@pc:~$ rm -r -f EPOS_Linux_Library EPOS-Linux-Library-En.zip
```
