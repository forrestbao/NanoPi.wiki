This document describes how to deploy binary images from FriendlyARM on NanoPi

# What You Need
Before playing with your NanoPi, you will need:
* NanoPi ready to go. The NanoPi is so small it is a good idea to secure it in place.
* a microSD/microTF card (64MB+, 4GB+ recomended)
* a microUSB cable
* a host computer running Ubuntu or Debian and connected to the Internet

# Preparing an Installation MicroSD Card
### Getting the SD card's device ID. 
Insert your microSD card to your host (e.g., via a card reader) and immediately run
~~~~
dmesg | tail
~~~~
You will see some output like this
~~~~
[40128.547182] systemd-hostnamed[20796]: Warning: nss-myhostname is not installed. Changing the local hostname might make it unresolveable. Please install nss-myhostname!
[40128.628488] sd 5:0:0:0: [sdb] 7626752 512-byte logical blocks: (3.90 GB/3.63 GiB)
[40128.629832] sd 5:0:0:0: [sdb] Write Protect is off
[40128.629837] sd 5:0:0:0: [sdb] Mode Sense: 0b 00 00 08
[40128.631684] sd 5:0:0:0: [sdb] No Caching mode page found
[40128.631695] sd 5:0:0:0: [sdb] Assuming drive cache: write through
[40128.640885]  sdb: sdb1 sdb2
[40128.646260] sd 5:0:0:0: [sdb] Attached SCSI removable disk
[40134.236345] EXT4-fs (sdb2): recovery complete
[40134.258570] EXT4-fs (sdb2): mounted filesystem with ordered data mode. Opts: (null)
~~~~
The device ID of the SD card is `/dev/sdb` according to the output above. You can also check your device ID by seeing what's added into the output of 
~~~~
cat /proc/partition
~~~~
or 
~~~~
mount
~~~~
### Programming the MicroSD Card
~~~~
git clone https://github.com/friendlyarm/sd-fuse_nanopi.git
cd sd-fuse_nanopi
sudo ./fusing.sh /dev/sdX MODE
~~~~
where `/dev/sdX` is the device ID found in the step above for the microSD card and `MODE` is one of sd or sdhc depending on the type of card.

# Using Debian Jessie 
Insert the MicroSD card into the MicroSD slot of your NanoPi. Pay attention to the orientation of the MicroSD card. Connect NanoPi to a host via a MicroUSB cable and NanoPi will be automatically powered on. If you can see the blue LED blinking, your board is up and running. The default Linux distro that comes with the binary image is Debian 8 Jessie. 

If the NanoPi is connected with an LCD (P43), you should see a Tux on the LCD. Once Debian finishes booting, a login prompt will show up on the LCD. 

### SSH into NanoPi via MicroUSB
After connecting your NanoPi to your host (running Ubuntu), run `dmesg` in the Shell of the host. 
If you see the following messages, your NanoPi is correctly connected to your host and runs well:
~~~~
[12601.100339] usb 2-1.7: Product: FriendlyARM Gadget v2.4
[12601.100343] usb 2-1.7: Manufacturer: Linux 4.1.2-FriendlyARM with s3c-hsudc
[12601.103192] cdc_acm 2-1.7:2.0: This device cannot do calls on its own. It is not a modem.
[12601.103368] cdc_acm 2-1.7:2.0: ttyACM0: USB ACM device
[12601.105300] cdc_ether 2-1.7:2.2 usb0: register 'cdc_ether' at usb-0000:00:1d.0-1.7, CDC Ethernet Device, 46:a1:e7:6d:5c:32
~~~~

You may see the NetworkManager of Ubuntu trying to establish connection to an Ethernet adapter and this might take a while. When it is done, run
~~~~
ifconfig 
~~~~
and you should see a new network device `usb0`:
~~~~
usb0      Link encap:Ethernet  HWaddr f2:69:57:49:29:c5  
          inet addr:192.168.100.202  Bcast:192.168.100.255  Mask:255.255.255.0
          inet6 addr: fe80::f069:57ff:fe49:29c5/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:14 errors:0 dropped:0 overruns:0 frame:0
          TX packets:151 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:1604 (1.6 KB)  TX bytes:27260 (27.2 KB)
~~~~
Note that the IP address for `usb0` may is the IP address that NanoPi assigns to your host via USB Ethernet. 

You can SSH into NanoPi as the user `root`:
~~~~
ssh root@192.168.100.1
~~~~
The default password for `root` is `fa`.

###Configuring Wi-Fi

We use Debian because we love `apt-get`, right? But, you need to connect NanoPi to the Internet first. 

After SSH to your NanoPi, please check the WiFi interface first. The "wlan" device is WiFi.
~~~~
ifconfig -a
~~~~
From the output, find the WiFi device's ID. 
By default the WiFi device is "wlan0". 

Then, create a configuration file `/etc/network/interfaces.d/YOUR_WIFI_ID` (e.g., `/etc/network/interfaces.d/wlan0`) with the following content (the example below is for WPA-PSK only. For other kinds of WiFi, check [here](http://linux.die.net/man/5/wpa_supplicant.conf))
~~~~
auto lo
iface lo inet loopback
auto wlan0
iface wlan0 inet dhcp
wpa-driver wext
wpa-ssid YourWiFiESSID
wpa-ap-scan 1
wpa-proto RSN
wpa-pairwise CCMP
wpa-group CCMP
wpa-key-mgmt WPA-PSK
wpa-psk YourWiFiPassword
~~~~
Please replace "YourWiFiESSID" and "YourWiFiPassword" with your WiFiESSID and password. 
After saving and closing the file, restart the network:
~~~~
/etc/init.d/networking restart
~~~~

You do not need to redo this again after powering on NanoPi again. However, if you use the same MicroSD card to boot multiple NanoPi, the WiFi device ID will change into "wlan1", "wlan2" and etc. You can reset it to "wlan0" by deleting the content of the file `/etc/udev/rules.d/70-persistent-net.rules` and reboot your NanoPi.

###Installing Debian Packages
Now, you can install packages via apt-get. You may change the repository server by editing `/etc/apt/sources.list`. A complete server list is at [http://www.debian.org/mirror/list]. Be sure to select the architecture with "armel".

Also note that the root FS may be limited by partition given to it. So you may run out of space if you install too many package. 

# Known issues
* The LCD will goes to blank screen (but the backlit is still on) after no activity on the terminal on the LCD for a while. The only way to wake it up is plugging a USB keyboard into the USB port of NanoPi and start to type something. To disable this behavior, you can add `consoleblank=0` to the kernel parameters in u-boot or at runtime using the command:
~~~
TERM=linux setterm -blank 0 > /dev/tty0
~~~