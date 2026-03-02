## Part 1 — Prepare an OU, user & workstation

To start, create A Test OU, Moving your named plain user and wks01-logan into it.

<img width="461" height="275" alt="{B563114A-39F4-4DC6-A7C4-39115B5CA3E8}" src="https://github.com/user-attachments/assets/c36964e4-9fcc-41ad-ba1b-2613d81f17ff" />

Using the commands below, you are able to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

```powershell
New-ADOrganizationalUnit -Name 'Insert OU Name' -ProtectedFromAccidentalDeletion $FALSE
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Remove-ADOrganizationalUnit -Identity "OU=OU_name,DC=domain,DC=domain(local)" -Recursive -Confirm:$false
```
<img width="1266" height="408" alt="{F6CE4FC7-8028-4F48-A15F-7FD4D4783E1F}" src="https://github.com/user-attachments/assets/4e59e875-d6fc-4021-bfdb-0832597e6f4c" />

Using this information, I made a powershell script to do all of these actions in the form of a menu linked [here](https://github.com/wetzel7/utilityScripts/blob/main/powershell/ouFunctions.ps1)

## Part 2 - Creating a share to deploy software

Install a feature on mgmt01 in order to be able to create a share 

* Server Manager > All servers > Right Click MGMT > Add Roles and Features

<img width="335" height="242" alt="{4C59F6D5-26FD-477F-AD66-2F746F14F7F6}" src="https://github.com/user-attachments/assets/96cd9b66-5117-4137-ad2a-c22618380e5d" />

Select the above roles, finish installation, and now this allows for mgmt01 to be used as a share location

---
Once back in server manager, go to File and Storage Services > Shares > Right click menu > New Share > SMB Quick Share > mgmt01 as the server

<img width="768" height="364" alt="{651CC976-9C28-44F3-AEF0-025BFFECAA42}" src="https://github.com/user-attachments/assets/57f69f1a-31cc-4c9a-ba0c-b04ba1a7de6b" />

Move the putty install file from wherever you saved it to the new share, located in this case at C:\Shares\Software

From wks01-logan, navigate to \\mgmt01-logan.logan.local\Software to view the installer

<img width="616" height="353" alt="{6213A8AE-46C1-4967-9A9B-786173FC6644}" src="https://github.com/user-attachments/assets/cf23b205-f189-4c07-9f4f-5244113e197c" />

---

## Part 3 - Group policy deploy 

From Add Roles and Features once again, select the Group Policy Management Feature to install on mgmt01-logan

<img width="168" height="22" alt="{DE7AFBF4-F779-41C9-ADFD-E5E062637DAE}" src="https://github.com/user-attachments/assets/30506d16-4426-4b1b-b948-7d1476843e1e" />

After installation, open Group Policy Management and create a GPO named 'Deploy SW' in the Software Deploy OU from earlier

<img width="770" height="237" alt="{F4068B3A-134E-48E4-A86A-E9207A017329}" src="https://github.com/user-attachments/assets/1faa78af-3a62-4e14-baba-d249c66e7b2f" />

From the Side Tree, Right Click and click edit to open the editor. In the tree down the policies path, expand into the software installation. From that page on the right panel, select new upon a right click > package > the location of the package in network share. Below is what the final product should look like. When setting the path, make sure you use \\mgmt01-logan.logan.local\software or whatever the network share path is, not the local path.

<img width="818" height="172" alt="{C4830A18-31C5-42E2-B637-2DBCAA759E02}" src="https://github.com/user-attachments/assets/b52208b4-ff00-4e93-bea9-f2f5457e1e0c" />

In order to validate this installation, Navigate to Event Viewer and search through Windows > System logs, filtering as seen below

<img width="535" height="195" alt="{6FEC04A5-D2BC-445F-A616-2222C4BB886C}" src="https://github.com/user-attachments/assets/0faaecf3-8a7c-4922-9727-bd3d2fc4d22b" />

The main filters are Information checked off and Event Sources which should be set as seen. The event ID is 302 for a successful install, and we can parse this with powershell using the below command 

```powershell
Get-EventLog -LogName System -InstanceID 302
```

Output:

<img width="1155" height="259" alt="{6AADA725-C8BB-4C7D-AD4C-9B42AB04D90B}" src="https://github.com/user-attachments/assets/71e3e5bd-1134-46b4-90bf-3461ff18235e" />
