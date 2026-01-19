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
2. Follow the FW wizard (http://10.0.5.2) and make the following changes:
```
hostname:fw01-yourfirstname
Domain: yourfirstname.local
Primary DNS Server 8.8.8.8
Uncheck block RFC1918 Private Networks (Step 4)
If you change the password, take steps to remember it
```
ad01 Setup (server core)
1. Change admin password upon being prompted to do so for first sign in
2. Use sconfig to configure the following
```
Network Settings
	IP:  10.0.5.5
	Netmask: 255.255.255.0
	Gateway: 10.0.5.2
	Preferred DNS: 10.0.5.2
Computer Name:  ad01-yourname
Manual Windows Update

```