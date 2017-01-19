At the early stages of this project, a Windows PC was used to run the controller. However, the idea of porting the system into an Embedded Linux device was present since the beginning. Therefore, in order to create platform-independent code, the cross-platform Qt libraries were chosen to manage multithreading, network sockets and serial port programming.

Although it is possible to compile Qt ARM binaries on a Windows PC, the procedure is complex and depends on specific Qt and compiler versions to work properly. Conversely, using a Linux PC (or virtual machine) is straightforward, so that will be the approach followed here. The following steps have been verified on a PC running Ubuntu 16.04 LTS; for other distributions there might be minor differences.

Open a console (CTRL + Alt + T) and install ARM hard float cross-compilers from repository:

```console
user@pc:~$ sudo apt install g++-arm-linux-gnueabihf
```

Then, download and extract the Qt source code. At the time of writing this guide, the latest version is 5.7.0:

```console
user@pc:~$ wget http://download.qt.io/official_releases/qt/5.7/5.7.0/single/qt-everywhere-opensource-src-5.7.0.tar.xz
user@pc:~$ tar -Jxf qt-everywhere-opensource-src-5.7.0.tar.xz
```

The Qt source code does not contain build specs for the BeagleBone Black. In order to add them, download the file [[mkspecs.tar.gz|Files/mkspecs.tar.gz]] and extract it in the `qtbase` subfolder:

```console
user@pc:~$ wget https://github.com/ulugris/orthosis/wiki/Files/mkspecs.tar.gz
user@pc:~$ tar -C qt-everywhere-opensource-src-5.7.0/qtbase -zxf mkspecs.tar.gz
```

Create a temporary build folder and configure:<sup>[1](#minqt)</sup>

```console
user@pc:~$ mkdir qtbuild
user@pc:~$ cd qtbuild
user@pc:~/qtbuild$ ../qt-everywhere-opensource-src-5.7.0/configure -release -v -opensource -confirm-license -prefix /usr/local/qt/5.7 -xplatform linux-arm-gnueabihf-g++ -device linux-beaglebone-g++ -device-option CROSS_COMPILE=arm-linux-gnueabihf- -no-gui -no-nis -no-gif -no-libjpeg -no-libpng -no-cups -no-harfbuzz -no-freetype -no-linuxfb -no-accessibility -no-evdev -no-largefile -no-qml-debug -no-iconv -nomake examples -nomake tests -skip 3d -skip activeqt -skip androidextras -skip canvas3d -skip charts -skip connectivity -skip datavis3d -skip declarative -skip doc -skip gamepad -skip graphicaleffects -skip imageformats -skip location -skip macextras -skip multimedia -skip purchasing -skip quickcontrols -skip quickcontrols2 -skip script -skip scxml -skip sensors -skip serialbus -skip svg -skip tools -skip translations -skip wayland -skip webchannel -skip webengine -skip websockets -skip webview -skip winextras -skip x11extras -skip xmlpatterns
```

Then, build and install:

```console
user@pc:~/qtbuild$ make -j4
user@pc:~/qtbuild$ sudo make install
```

According to the configuration command issued before (`-prefix` parameter), the libraries are installed to `/usr/local/qt/5.7`. In order to install them on the BeagleBone, create an archive and send it to the BeagleBone:

```console
user@pc:~/qtbuild$ tar -cJvf qt5.7.0-armhf-gcc5.4.tar.xz /usr/local/qt/5.7
user@pc:~/qtbuild$ scp qt5.7.0-armhf-gcc5.4.tar.xz debian@192.168.7.2:/home/debian/
```

Since the Debian image running on the BeagleBone uses a GCC version older than that included in Ubuntu 16.04, the standard C++ library from the PC must also be copied:

```console
user@pc:~/qtbuild$ scp /usr/arm-linux-gnueabihf/lib/libstdc++.so.6.0.21 debian@192.168.7.2:/home/debian/
```

The libraries must be unpacked to the proper location on the BeagleBone:
```console
user@pc:~/qtbuild$ ssh debian@192.168.7.2

debian@beaglebone:~$ cd /
debian@beaglebone:/$ sudo tar -Jxf ~/qt5.7.0-armhf-gcc5.4.tar.xz
debian@beaglebone:/$ sudo chown root:staff usr/local/qt/5.7 -R
debian@beaglebone:/$ sudo chmod 2775 usr/local/qt/5.7 -R
debian@beaglebone:/$ cd
debian@beaglebone:~$ rm qt5.7.0-armhf-gcc5.4.tar.xz
```

And the Standard C++ library must also be installed over the older one:

```console
debian@beaglebone:~$ sudo mv libstdc++.so.6.0.21 /usr/lib/arm-linux-gnueabihf
debian@beaglebone:~$ cd /usr/lib/arm-linux-gnueabihf
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo chown root:root libstdc++.so.6.0.21
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo rm libstdc++.so.6
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ sudo ln -s libstdc++.so.6.0.21 libstdc++.so.6
debian@beaglebone:/usr/lib/arm-linux-gnueabihf$ exit
```

Once the libraries are built and installed on both the PC and the BeagleBone, all temporary files can be safely deleted:

```console
user@pc:~/qtbuild$ cd ..
user@pc:~$ rm -r -f qtbuild mkspecs.tar.gz qt-everywhere-opensource-src-5.7.0*
```

<a name="minqt">1:</a> this creates a minimal Qt system with only "base" and "serialport" modules.  
