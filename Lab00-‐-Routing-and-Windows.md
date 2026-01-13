## Lab Synopsis: 


Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

### Lab Procedure:

pfSense Console Setup:

1. Boot the firewall VM and at the console menu select option 2 to set interface IPs.
2. Assign em0 as the WAN interface.
3. Assign em1 as the LAN interface.
4. Do not configure VLANs when prompted.

```
WAN Configuration (em0):
1. Set the IPv4 address to 10.0.17.118.
2. Set the subnet mask to /24.
3. Set the upstream gateway to 10.0.17.2.
4. Do not enable IPv6.
5. Do not enable HTTP services or a DHCP server on the WAN interface.
```
```
LAN Configuration (em1):
Set the IPv4 address to 10.0.5.2.
Set the subnet mask to /24.
Do not enable IPv6.
```

We will complete our configuration using the web interface from our Windows 10 system (wks01)

wks01 Setup (webconfiguration):
1. Give wks01 the following network adapter traits:
```
ip: 10.0.5.100
netmask: 255.255.255.0
gateway/dns: 10.0.5.2
```
2. 