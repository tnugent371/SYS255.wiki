# Lab1: Lab Doc

This lab doc will overview the basic setup for using a pfSense VM as a firewall for a Windows 10 VM.

> Ensure you are logged into Proxmox, that your view mode is set to Pool View, as Server View is the default, and that your SYS255 folder is opened.

![](https://github.com/Twigg021/SYS255/blob/main/images/proxmox_home.png)

This will be the starter page for this lab.  The two VMs highlighted in red, WKS01 (Windows 10) and FW01 (pfSense), will be the two VMs used in this lab.

First, we'll start by setting up these VMs to be on the correct WAN/ LANs so that they can connect to each other and the wider internet.

To preface, we will be editing the Network Devices.  By default, these will be net# and will be referred to as such; however, there is no difference if it is instead em# or any other variation.

> Select the WKS01 VM

> Go to Hardware

> Double click on net0

> Open the Bridge dropdown

In order to use the pfSense VM as a firewall, it needs to be on the same local area network (LAN).

> Select the Bridge with a comment marking it as a LAN network for this class

> Click Ok

Now, we'll do a similar setup for the pfSense VM

> Select the FW01 VM

Here, the setup will be slightly different.  net0 will be our WAN interface, connecting to the wider internet.

> Double-click on net0

> Open the Bridge Dropdown

> Select the Bridge with a comment marking it as a WAN network for this class

> Click Ok

net1, unlike net0, will be LAN so that it can communicate properly with our Windows VM.

> Double-click on net1

> Open the Bridge Dropdown

> Select the Bridge with a comment marking it as a LAN network for this class, the same one as earlier

> Click Ok

### **So far, you have: for the <u>Windows 10/ WKS01 VM set net0 to LAN</u> and for the <u>pfSense/ FW01 VM set net0 to LAN and net1 to WAN</u>**

That should be all the configuration needed for this lab.  Now, we'll move on and work within the VMs.

> Start FW01

> Go to the console; you may need to wait a minute for it to boot


## Summary

WKS01: Set net0 to LAN
FW01: Set net0 to WAN, and net1 to LAN





