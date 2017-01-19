## Installing the OS

The BeagleBone comes with Debian Jessie preinstalled. Older models had a 2 Gb eMMC memory with Ångström Linux, but the current versions come with 4 Gb eMMC and run Debian Linux by default. The official image includes a desktop environment and lots of additional software, so there are many unnecessary running processes and little free space left in the eMMC.

In this project a lightweight, console-only Debian Jessie image has been used instead. [This page](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian) contains links to many different Debian images for the BeagleBone and BeagleBoard-X15: just download the BeagleBone image under the "Jessie Snapshot console" section. At the time of writing this guide, the most current version is [2017-01-15](https://rcn-ee.com/rootfs/bb.org/testing/2017-01-15/console/bone-debian-8.7-console-armhf-2017-01-15-2gb.img.xz), but the page changes frequently, so your mileage may vary.

The install process is very simple, just download the image and write it to a microSD card, using the Linux `dd` command:

```console
user@pc:~$ wget https://rcn-ee.com/rootfs/bb.org/testing/2017-01-15/console/bone-debian-8.7-console-armhf-2017-01-15-2gb.img.xz
user@pc:~$ xzcat bone-debian-8.7-console-armhf-2017-01-15-2gb.img.xz | sudo dd of=/dev/sdX
```

**IMPORTANT:** before running the second command, double check that `/dev/sdX` corresponds to the microSD card.



On Windows systems, you can use either [Etcher](http://etcher.io) or [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) for this task. Once the Debian image is written to the microSD, insert it into the BeagleBone and power it up. If everything went well, the user LEDs will start blinking, and, after a few seconds, the LED closest to the edge of the board will end up flashing with a heartbeat-like pattern.

## Accessing the BeagleBone

The first step is to make sure we can access the BeagleBone through the USB connection. This works automatically on Linux. However, Windows systems require the installation of a driver and some further adjustments, depending on the OS version.

### Setup for Windows systems

Install the [BeagleBone Black drivers](https://beagleboard.org/getting-started) for Windows. In Windows 10, there is a driver signature verification that prevents their installation, so you need to temporarily disable it:

* Restart the computer, holding down the Shift key whilst clicking on "Restart".
* Click on "Troubleshoot".
* Select "Advanced Options".
* Select "Startup Settings".
* Click on "Restart".
* After restart, press F7.

Now you can run the driver installer. The signature verification will be enabled again after the next reboot.

On some computers, Windows does not correctly recognize the BeagleBone's USB Ethernet adapter. Open the **Device Manager** (press the Windows Key + R and enter `devmgmt.msc`), and look for "Linux USB Ethernet/RNDIS Gadget" under "Network adapters". If you can't find it, there should be a "Serial USB-Device (COMx)" under "Ports (COM & LPT)" instead. Right-click it and select "Update Driver Software...", then "Browse my computer for driver software" and then "Let me pick from a list of device drivers on my computer". Finally choose "Linux USB Ethernet/RNDIS Gadget".

### SSH into the BeagleBone

Now, the BeagleBone should be reachable at `192.168.7.2`, with default username `debian` and password `temppwd`. If you are using a Linux PC or virtual machine, use `ssh`:

```console
user@pc:~$ ssh debian@192.168.7.2 
```

On Windows systems, you can connect using [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html):

```
C:\>putty debian@192.168.7.2
```

## Optional: flash image to the eMMC
The BeagleBone is now running the OS from the microSD card. In general, it is preferrable to boot from the onboard eMMC memory, thus leaving the microSD free as a removable storage device. To flash the image to the eMMC, log into the BeagleBone and edit the file `/boot/uEnv.txt`:

```console
user@pc:~$ ssh debian@192.168.7.2

debian@beaglebone:~$ sudo nano /boot/uEnv.txt
```

Towards the end of the file, there is a line reading `#cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh`. Uncomment it by deleting the leading `#` symbol, close the file (CTRL + X, select Yes), and reboot the BeagleBone:

```console
debian@beaglebone:~$ sudo reboot
```

After a few seconds, the four user LEDs will start flashing in a *Knight Rider* pattern. When the LEDs shut down, remove the microSD and reboot again. This time the BeagleBone should boot from the eMMC.

If you prefer not to flash the eMMC and boot always from the microSD, it is a good idea to expand its main partition to fill the whole card:

```console
debian@beaglebone:~$ cd /opt/scripts/tools/
debian@beaglebone:~$ sudo ./grow_partition.sh
debian@beaglebone:~$ sudo reboot
```

## Connecting the BeagleBone to the Internet

In order to install updates and additional software packages, the BeagleBone needs access to the Internet, which is not provided by the USB connection. However, the Internet connection of the host PC can be shared with the USB interface. This is achieved differently on Linux and Windows.

### Sharing Inernet on Linux

In general, the USB network interface will appear in the PC as `usb0`. It can be identified by issuing `sudo ifconfig -a` before and after connecting the BeagleBone to the PC, and checking which interface only appears when the BeagleBone is connected. We must also identify the interface providing the Internet connection we want to share. Once both interfaces are identified (let's assume the Internet interface is `eth0`), issue the following commands:

```console
user@pc:~$ sudo iptables -A FORWARD -o eth0 -i usb0 -s 192.168.7.0/24 -m conntrack --ctstate NEW -j ACCEPT
user@pc:~$ sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
user@pc:~$ sudo iptables -t nat -F POSTROUTING
user@pc:~$ sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
user@pc:~$ sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
```

The iptables need to be set-up at each boot. In order to make them permanent, save the configuration to a file:

```console
user@pc:~$ sudo iptables-save > /etc/iptables.beaglebone
```

then edit `/etc/rc.local` and add the following before the `exit 0` line:

```
iptables-restore < /etc/iptables.beaglebone
```

To make IP forwarding also permanent, edit `/etc/sysctl.conf` and uncomment the line reading `#net.ipv4.ip_forward=1`.

### Internet Connection Sharing (ICS) on Windows

Open the **Network Connections** control panel (press the Windows Key + R and enter `ncpa.cpl`). Then, right click on the Internet adapter, select "Properties" and open the "Sharing" tab. Enable "Allow other network users to connect through this computer's Internet connection". If there is more than one additional network adapter, a "Home networking connection" drop-down list will be presented. Select the BeagleBone adapter (the one presentd in the Control Panel as "Linux USB Ethernet/RNDIS Gadget").

Right click on the BeagleBone connection, select "Properties" and double click on "Internet Protocol Version 4 (TCP/IPv4)". Change the IP address (ICS assigns `192.168.137.1` by default) to `192.168.7.1`.

## BeagleBone Configuration

In order to access the Internet through the USB connection, SSH into the BeagleBone and issue the following command:

```console
debian@beaglebone:~$ sudo route add default gw 192.168.7.1
```

This setting will be lost upon reboot. It can be made permanent, but it is better to leave it as temporary, since it can conflict with the WiFi connection later.

Open the file `/etc/resolv.conf`, and edit the `nameserver` line so it reads:

```
nameserver 8.8.8.8
```

The `8.8.8.8` address corresponds to Google's primary DNS server. If you know the addresses used by your ISP, they can be used instead: just add one `nameserver` line for each server.

If the Ethernet port is not in use, it will delay the boot process waiting for a DHCP server. In order to accelerate boot, edit the file `/etc/network/interfaces`, and change the line reading `iface eth0 inet dhcp` to `iface eth0 inet manual`. After rebooting the BeagleBone (`sudo reboot`), Internet connection should work. Check it by updating and upgrading packages, and installing some packages that will be required later:

```console
debian@beaglebone:~$ sudo apt update
debian@beaglebone:~$ sudo apt dist-upgrade
debian@beaglebone:~$ sudo apt install wpasupplicant xz-utils gdbserver
debian@beaglebone:~$ sudo apt-get clean
```

Configure the time zone:

```console
debian@beaglebone:~$ sudo dpkg-reconfigure tzdata
```

Add `UseDNS no` at the end of `/etc/ssh/sshd_config` to speedup SSH login.

Enable UARTs 2 and 4 (for connecting the IMUs) by editing the `#cape_enable` line in `/boot/uEnv.txt`:

```
cape_enable=bone_capemgr.enable_partno=BB-UART2,BB-UART4
```

Disable HDMI to free some potentially useful pins by uncommenting the `#dtb=am335x-boneblack-emmc-overlay.dtb` line:

```
dtb=am335x-boneblack-emmc-overlay.dtb
```

After editing the file, reboot and check if `/dev/ttyO2` and `/dev/ttyO4` are available.


## Configure Wireless Networking

Once the BeagleBone is properly configured, the next step is to configure wireless networking. The BeagleBone supports several [WiFi USB dongles](http://elinux.org/Beagleboard:BeagleBoneBlack#WIFI_Adapters). In this project, an [Edimax EW-7811Un](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n150/ew-7811un/) has been used. This dongle, and in general all models based on the RTL8192Cu chipset, do not work properly with the driver bundled with the BeagleBone kernel. The solution is to compile the driver from source:

```console
debian@beaglebone:~$ sudo apt install git linux-headers-`uname -r` build-essential dkms
debian@beaglebone:~$ git clone https://github.com/pvaret/rtl8192cu-fixes.git
debian@beaglebone:~$ sudo dkms add rtl8192cu-fixes
debian@beaglebone:~$ sudo dkms install 8192cu/1.10
debian@beaglebone:~$ sudo depmod -a
debian@beaglebone:~$ sudo cp rtl8192cu-fixes/blacklist-native-rtl8192.conf /etc/modprobe.d/
debian@beaglebone:~$ sudo rm -r rtl8192cu-fixes
```

In general, the WiFi interface will be named `wlan0` or something similar. In newer versions of Debian, network interfaces are given [unique names](https://www.freedesktop.org/wiki/Software/systemd/PredictableNetworkInterfaceNames/), and this causes problems when the IP address is assigned by a DHCP server. The official solution, which is already implemented by default in our Debian image, is to disable the interface renaming by adding `net.ifnames=0` to the kernel command line. However, in some versions there is a bug in a `systemd` script, and this doesn't work. The solution is to use an (also documented) alternative method:

```console
debian@beaglebone:~$ cd /etc/udev/rules.d
debian@beaglebone:/etc/udev/rules.d$ sudo ln -s /dev/null 80-net-setup-link.rules
```

Now, in order to connect to a WiFi network protected with WPA2, use `wpa_passphrase` to generate an encrypted passphrase:

```console
debian@beaglebone:~$ wpa_passphrase "example SSID"
```

enter a password, for instance "example PASS", and it will return:

```bash
network={
        ssid="example SSID"
        #psk="example PASS"
        psk=db2be569b637c3e83ee834fe9cc0864a71129f57173c2212c9c367b1bd21697a
}
```

Create a file named `/etc/wpa_supplicant/wpa_supplicant.conf` and add the following content (with your SSID and psk):

```bash
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="example SSID"
    psk=db2be569b637c3e83ee834fe9cc0864a71129f57173c2212c9c367b1bd21697a
    proto=RSN
    key_mgmt=WPA-PSK
    auth_alg=OPEN
    pairwise=CCMP
    id_str="example"
}
```

Then, edit the file `/etc/network/interfaces` and add the following (change `wlan0` to the corresponging interface name if required):

```bash
# Wireless interface
allow-hotplug wlan0
iface wlan0 inet manual
    wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

iface default inet dhcp
```

In case you want to use a static IP address, for instance `192.168.137.100`:

```bash
# Wireless interface
allow-hotplug wlan0
iface wlan0 inet manual
    wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

iface example inet static   
    address 192.168.137.100
    netmask 255.255.255.0
    network 192.168.137.0
    gateway 192.168.137.1

iface default inet dhcp
```

Where the `gateway` is the router address, or that of the host PC in case you are using a shared Internet connection.

Reboot the BeagleBone, and try to SSH to the new IP address to verify that everything is working properly.