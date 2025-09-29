```
Assigned IP: 10.0.17.112
Upstream IP: 10.0.17.2

Lan IPs
fw01:   10.0.5.2
wks01:  10.0.5.101
dhcp01: 10.0.5.3
ad01:   10.0.5.5

Advanced pw for all

Start by setting network devices
> fw01-net0:   WAN  
> fw01-net1:   LAN  
> wks01-net0:  LAN  
> dhcp01-net0: LAN  
> ad01-net0:   LAN  

Now that that is complete, we'll next go ahead and get the firewall squared away.
> Select 1, then set net0 to WAN and net1 to LAN
> Select 2, set net0/WAN to 10.0.17.112/24
> Select 2, set net1/LAN to 10.0.5.2/24

```