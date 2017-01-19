A few packages need to be installed on the PC in order to build and run the code. [Git](https://git-scm.com/) is needed for getting the source code. The remote Graphical User Interface (GUI) is written in Python using [PyQt](https://riverbankcomputing.com/software/pyqt/intro), and [guiqwt](https://pypi.python.org/pypi/guiqwt) has been chosen for the real-time plots. Other Python graphics libraries such as [pyqtgraph](http://www.pyqtgraph.org/) can be used instead with minor changes. Run the following command:

```console
user@pc:~$ sudo apt install git python-guiqwt
```

The interface works on either Python 2 or Python 3, so you can install `python3-guiqwt` instead if you prefer.

After installing the prerequisites, the KAFO controller code can be cloned from the Github repository:

```console
user@pc:~$ git clone https://github.com/ulugris/orthosis
```

Then, launch Qt Creator and open the `Beaglebone/Orthosis.pro` file. Choose the "Beaglebone" kit in the next screen, and click on "Configure project". Now the project can be compiled (CTRL + B) and/or run (CTRL + R). The lower "Application Output" pane should display the output from the BeagleBone.

Once the program is running on the BeagleBone, launch the GUI to configure and control the system:

```console
user@pc:~$ cd orthosis/Python
user@pc:~orthosis/Python$ python Orthosis.pyw
```

Before running the GUI, make sure it is using the right network interface to connect to the BeagleBone. Open the file `Orthosis.pyw`, and change the IP address in the line reading `LOCALIP = "192.168.137.1"` to the local address of the corresponding interface. If the GUI is run from a Virtual Machine, network traffic reaching port 8889 of the host machine must be redirected to the guest. An easier solution is to run the GUI directly on the host OS. In case the host OS is Windows, [WinPython](http://winpython.github.io/) comes with **guiqwt** preinstalled, and is very easy to setup.

The GUI has two buttons:

  * The "Connect/Enable/Disable" button is used to connect to the BeagleBone. The system uses UDP protocol, so no actual "connection" is established: it just loads the system parameters and lets the BeagleBone know to which IP it should send the real-time plot packets. Once the system is connected, the button is used to turn the motors on or off. When turned on, they perform a "Homing" operation to find the knee extension limit and reset the incremental encoders.
  * The "Start/Stop" button starts or stops the control loop. After hitting "Start", the real-time plots show the sensor measurements and the motor angles. When stopped, the motors keep the knees locked at the current position.

![Python GUI](Images/GUI.png?raw=true "GUI")

After everything is tested and working properly, a "Release" build can be installed on the BeagleBone and configured to start automatically at boot (for instance using **systemd**).
