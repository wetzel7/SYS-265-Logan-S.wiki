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