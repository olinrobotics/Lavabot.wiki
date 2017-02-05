# Networking Problems
## Can't see ODROID on network
If you're having trouble connecting to the ODROID when it's connected to your computer via Ethernet, the best thing to do is to connect the ODROID to a monitor and keyboard so you can see what's going on. Once you've logged in as root on the ODROID, check the status of its Ethernet adapter by running `ifconfig eth0`. (If nothing is output, run `ifconfig eth0 up` and then `ifconfig eth0`.)
You're looking for something like the bolded text (`inet addr:` followed by an IP address and other stuff)
> eth0 Link encap:Ethernet  HWaddr 28:f1:0e:20:3d:ff

>**inet addr:10.42.0.1  Bcast:10.42.0.255  Mask:255.255.255.0**

>inet6 addr: fe80::2af1:eff:fe20:3dff/64 Scope:Link

>UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1

>RX packets:5083 errors:0 dropped:0 overruns:0 frame:0

>TX packets:14858 errors:0 dropped:0 overruns:0 carrier:0

>collisions:0 txqueuelen:1000 

>RX bytes:560578 (560.5 KB)  TX bytes:1029476 (1.0 MB)

>Interrupt:16 Memory:e2200000-e2220000 

If you see everything else but that line, try running `dhclient eth0` to try obtaining an IP address. Then run `infconfig eth0` again.

If you're able to get an IP address by running `dhclient`, but you keep losing it every time you restart, then you should try changing your network configuration file. [Follow the instructions for automatically configuring the Ethernet interface](https://wiki.debian.org/NetworkConfiguration#Setting_up_an_Ethernet_Interface) (don't go the manual route unless you know what you're doing). After you've followed those instructions, run `service network-manager restart` to restart the networking service.

If that doesn't get you online, there is a hackish way around it that should work. You can tell Linux to run the same commands you typed in the beginning automatically each time it boots. You're going to need to create a startup script in `/etc/init.d/`, so go ahead and type `nano /etc/init.d/configeth0.sh`. Then type the following into the new file:

>\#!/bin/bash

>echo 'Configuring network the hackish way...'

>ifconfig eth0 up

>dhclient eth0

Then press Ctrl-O, press Enter, and then press Ctrl-X. (Those commands start the file save process, confirm the file name and actually save, and then exit nano text editor, respectively). Then run `chmod +x /etc/init.d/configeth0.sh` followed by `update-rc.d configeth0.sh defaults 90`.

Now restart your computer by typing `reboot` and pressing Enter. Give it a couple minutes to restart and hopefully it works!

Tip: If the ODROID gets stuck trying to configure the network for about a minute and a half on boot, you can edit `/etc/network/interfaces` and comment out the `auto` lines using `#`. (If your WiFi is working, don't comment out the lines containing `wlan0` though.)