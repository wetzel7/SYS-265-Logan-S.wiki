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

***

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
3. Set up a local administrator account

***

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
3. Using command line, invoke powershell to install AD and create a new forest
```
Installing AD:
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install a Forest:
Install-ADDSForest -DomainName logan.local
(Read through the install prompts, and it will take some moments & of course an auto reboot.)

Once rebooted, exit to cli and whoami to confirm you are the domain administrator, not the local admin
```

Mgmt01 Setup (Server 2019 GUI)
1. Using Sconfig, configure the following
```
make updates manual
MGMT01 should have the IP address of 10.0.5.10
gateway of 10.0.5.2
DNS should be set to the IP of the new DNS server (10.0.5.5)
Hostname should be mgmt01-firstname

Once above done, join it to your domain

Again, Post reboot ensure you are using the domain administrator account
```
2. On Mgmt01, install the following, and add ad01 to the list of managed servers

<img width="249" height="157" alt="image" src="https://github.com/user-attachments/assets/5e9e0e01-b227-49f3-837b-06b637209591" />


Domain users

Using Active Directory Users and Computers, create the following domain named users:
```
first.lastname (domain named user)
first.lastname-adm (domain named admin)
```
Add your -adm account to the Domain Admins group

DNS

Ensure DNS tools are installed on the management box, then proceed
```
Create a reverse zone lookup for 10.0.5
Create an A record and PTR record for fw01-logan
Create PTR records for mgmt01 and ad01
```

Join wks01 to the domain

Deliverables!

Windows Server Core:

The Server Core option is a minimal installation option that's available when you deploy the Standard or Datacenter edition of Windows Server. Server Core includes most but not all server roles. Server Core has a smaller disk footprint, and therefore a smaller attack surface due to a smaller code base.

Containerization:

Containerization is the packaging of software code with just the operating system (OS) libraries and dependencies required to run the code to create a single lightweight executable—called a [container](https://www.ibm.com/topics/containers)—that runs consistently on any infrastructure.

Powershell:

PowerShell is a shell program developed by Microsoft for task automation and configuration management. As is typical for a shell, it provides a command-line interpreter for interactive use and a script interpreter for automation via a language defined for it.