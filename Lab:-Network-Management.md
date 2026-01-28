## Lab Synopsis:

In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.

***

### pfSense SNMP Daemon Setup:

Go to the web GUI dashboard, and under Services locate SNMP and enable the Daemon, as well as bind it to the LAN

<img width="704" height="455" alt="image" src="https://github.com/user-attachments/assets/6ead49a5-adf6-4158-9590-e320319dfe58" />

<img width="666" height="440" alt="image" src="https://github.com/user-attachments/assets/77be4650-08fd-4183-a01a-cb4539638e47" />

To restart the service, there is a large red restart arrow to the top of the Web GUI page that will do the job.

***

### Configure nmon01 with the below specs

10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostnamed, nmon01-yourname, records, sudo named user, disable root SSH, and manage with your sudo account via PuTTY or Powershell/SSH from mgmt01 (FYI: last reminder)

For DNS, IP, and domain to search suffix, and hostname, you may use sudo nmtui

for records, add the box to PTR and A name records in your mgmt box in DNS manager

to create a sudo named user, sudo useradd ____ && sudo passwd ____ && sudo usermod -aG wheel _____

to remove root access via SSH, see [here](https://github.com/wetzel7/SYS-255-Logan-S/wiki/Securing-SSH-Assignment)


***


### Install and Test SNMP Client on nmon01 and web01

1. after SSH'ing in to manage the nmon box from mgmt, use sudo dnf install net-snmp-utils to install snmp client on the box

2. after ssh'ing into the web01 box from mgmt, use sudo dnf install net-snmp-utils net-snmp to install

3. Since the default config file is too large and doesn't suit our purposes, make a backup using the cp command and then rm the original and remake it in vi, containing the following

<img width="396" height="104" alt="image" src="https://github.com/user-attachments/assets/835050ac-05ac-4808-89c1-c439de9465a1" />

4. Follow the following remainder of steps for snmp on web01

* enable and start the snmpd service - systemctl enable snmpd && systemctl start snmpd
* check the status of the snmpd service and debug any errors - systemctl status snmpd
* allow port 161/udp or the snmp service through the firewall permanently - sudo firewall-cnd --add-port=161/udp
* From nmon01, query web01 using snmpwalk -Os -c (community string here) -v2c (hostname) system

<img width="865" height="231" alt="image" src="https://github.com/user-attachments/assets/4916761d-60ff-4dbf-8b72-88b83d0ba7a6" />


***

### Installing SNMP service on AD01 from mgmt using server manager

1. use server manager add roles and features to add snmp service on ad01

***

### Installing SNMP tools RAF on MGMT01 from mgmt using server manager

1. Using server manager, go to RSAT in features and check snmp tools to install

***

### SNMP service on ad01

When attempting to remote computer management for remote ad01 server due to firewall, invoke a powershell session with ad01 from mgmt01 and change the firewall rules 

1. invoke powershell session from mgmt to ad01 using Enter-PSSession

2. Use Set-NetFirewall

3. Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01. (shown below)

<img width="356" height="432" alt="image" src="https://github.com/user-attachments/assets/cdbc32ad-bbdd-4640-8012-c29605a3d632" />

 4. restart the service using the computer management more options right click on the service

### Further Research

#### Community Strings:

#### TCP Dump

#### SnmpWalk