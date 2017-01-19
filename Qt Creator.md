Install Qt Creator and the multiarch GDB debugger:

```console
user@pc:~$ sudo apt install qtcreator gdb-multiarch
```

If you are running Ubuntu in a Virtual Machine with 3D acceleration enabled, Qt Creator will not run properly. The best solution is to disable the 3D accelerated plugins:

```console
user@pc:~$ qtcreator -noload Welcome -noload QmlProfiler -noload QmlDesigner
```

In order to make this permanent, edit the menu launcher:

```console
user@pc:~$ sudo gedit /usr/share/applications/qtcreator.desktop
```

and change the Exec line so it reads

```
Exec=qtcreator %F -noload Welcome -noload QmlProfiler -noload QmlDesigner
```

Now Qt Creator must be configured for cross-compiling. The idea is to build the binaries on the PC, then deploy them to the BeagleBone and run and/or debug them remotely via SSH. Therefore, the first step is to configure an SSH connection. Open Qt Creator, select "Tools / Options..." on the menu. Then, select "Devices" on the left, and push the "Add..." button. In the next window, select "Generic Linux Device", and enter the following in the configuration dialog (the IP address may be different if you are using a WiFi connection):

![SSH Configuration](Images/SSH.png?raw=true "SSH")

If everything went successfully, now Qt Creator can connect to the BeagleBone. The next step is to add the ARM compiler to the compilers list. Select "Build & Run" on the left and go to the "Compilers" tab. Add a new GCC-type compiler, and configure it as follows (hit "Apply" when done):

![ARM Compiler Configuration](Images/Compiler.png?raw=true "Compiler")

In order to remotely debug the code, the Multiarch GDB debugger must also be configured. This is done in the "Debuggers" tab, with the following options (hit "Apply" again):

![Multiarch Debugger Configuration](Images/Debugger.png?raw=true "Debugger")

The last element needed for building code for the BeagleBone is the ARM Qt library, which is set in the "Qt Versions" tab. Press "Add..." and select the file `/usr/local/qt/5.7/bin/qmake`:

![Qt Configuration](Images/Qt.png?raw=true "Qt")

After hitting "Apply" once again, all three elements are configured, and a "Kit" can be defined for building and debugging code for the BeagleBone. Go to the "Kits" tab and add a new one with the following options:

![Kit Configuration](Images/Kit.png?raw=true "Kit")
