This lab doc will overview the basic setup for using a pfSense VM as a firewall for a Windows 10 VM.

> Ensure you are logged into Proxmox, and that your view mode is set to Pool View, as Server View is the default, and that your SYS255 folder is opened.

![](https://github.com/Twigg021/SYS255/blob/main/images/proxmox_home.png)

This will be the starter page for this lab.  The two VMs highlighted in red, WKS01 (Windows 10) and FW01 (pfSense), will be the two VMs used in this lab.

First, we'll start by setting up these VMs to be on the correct WAN/ LANs so that they can connect to each other and the wider internet.

> Select the WKS01 VM

> Go to Hardware

> Double click on Network Device

> Open the Bridge dropdown

In order to use the pfSense VM as a firewall, it needs to be on the same local area network (LAN).

> Select the Bridge with a comment marking it as a LAN network for this class

> Click Ok

Now, we'll do a similar setup for the pfSense VM

> Select the FW01 VM

Here, the setup will be slightly different.  Network Device 1, or net0 as it is likely labeled, will be our WAN interface, connecting to the wider internet.

> Double-click on the upper Network Device (likely net0 or em0)

> Open the Bridge Dropdown

> Select the Bridge with a comment marking it as a WAN network for this class

> Click Ok

Network Device 2, unlike Network Device 1, will be LAN so that it can communicate properly with our Windows VM.

> Double-click on the lower Network Device (likely net1 or em1)

> Open the Bridge Dropdown

> Select the Bridge with a comment marking it as a LAN network for this class

> Click Ok


