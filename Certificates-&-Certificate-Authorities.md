### Objectives

* Create Root + Sub CAs
* Create custom cert templates
* Deploy custom cert templates for auto enrollment via GPO


### Prepare

Certificate Authorities (CA) are paramount in creating the “web of trust” we use daily. In this exercise as reviewed in class, you will create 2 CAs and deploy a custom certificate template for user auto enrollment via GPO.

Additionally, as we discussed in class in this and previous exercises, this exercise provides ~ 80% which requires you to provide the remaining portion. The referenced “Reliable Resources” are rather solid sources which provide in-depth technical detail. Industry relies heavily on in-depth technical resources like this, so I’m introducing this method of learning as yet another way of augmenting your technical learning.

### Installing a CA
* Add AD CS role on ad01 
<img width="226" height="20" alt="{F9D489A6-FC2F-4EEF-A8D0-1F74D9A7F399}" src="https://github.com/user-attachments/assets/b0468818-ca3a-4fbb-92db-1f741b177fb5" />

* Select its role to CA 
<img width="294" height="144" alt="{2EAD50DF-7080-4287-9291-98DB74758566}" src="https://github.com/user-attachments/assets/40c553c7-a803-4d72-8538-df5c0d55d6eb" />

* Once installation is finished, select to configure AD CS
<img width="582" height="228" alt="{F79CA472-26DB-488B-9218-E062BB96BEEE}" src="https://github.com/user-attachments/assets/1a788081-18d7-4ec4-baf4-152230554554" />

***

**Since we’re making an Enterprise CA, best make certain -adm account is in the Enterprise Admins group before proceeding.**

### Configuring the CA

* Select CA role.
<img width="279" height="183" alt="{FFA7E723-ADB3-41AA-A79A-7D719A9EE0C3}" src="https://github.com/user-attachments/assets/2e3c42e5-debf-4709-a272-92c22de4a094" />

* Select Enterprise CA setup type.
<img width="503" height="84" alt="{5C65DA3A-B488-49A3-9B1D-81B8CAE41600}" src="https://github.com/user-attachments/assets/c20a6231-d580-40db-8298-0269d3facfb2" />



* Select Root CA
<img width="453" height="52" alt="{8D8DD56F-A4D0-47EA-A197-D9F7140FBA4C}" src="https://github.com/user-attachments/assets/e93a0a1c-142c-4214-af60-8475cc442ea0" />

* Since it is the first CA. Create a new private key
<img width="482" height="63" alt="image" src="https://github.com/user-attachments/assets/ddc35217-9399-4340-b11e-6f1d1019e45b" />

* SHA512 at 4096-bit key length is fairly strong
<img width="537" height="188" alt="image" src="https://github.com/user-attachments/assets/a1a1e6cd-eb4e-4462-954f-fa06687b736b" />


* Specify a Common Name which identifies you
<img width="541" height="285" alt="image" src="https://github.com/user-attachments/assets/1445c714-2cb5-4e37-bc62-119cc29f6c8e" />

* Specify 7 years for the validity period (lucky number and all)
<img width="507" height="164" alt="image" src="https://github.com/user-attachments/assets/06ac8403-8aa1-44cd-91e0-f36da313d189" />

* Review and click configure
<img width="461" height="318" alt="image" src="https://github.com/user-attachments/assets/9cb4b408-8a3b-44c8-84ac-33cbf6f25611" />


***

As you have done previously a few times, with the new service and its configuration is on ad01, now add the appropriate feature on mgmt01. 

* server manager > all servers > mgmt01 > add roles and features > features > remote server admin tool > role admin tools > active directory certificate services tools
<img width="311" height="133" alt="image" src="https://github.com/user-attachments/assets/a7f77e83-a378-4404-87c9-a61549d15d99" />

Using the new feature on mgmt01, export the cert to a file and put it in a share

* ado1 > certification authority > logan-AD01-LOGAN-CA > properties > certificate #0 > details > copy to file > DER encoded binary > name: logan-AD01-LOGAN-CA
* new share for certs: File and Storage Services > Shares > start the New Share Wizard > SMB Share - Quick > Enter Name ("Certs")
* move cert from Windows/system32 to \ad01\certs
<img width="663" height="116" alt="image" src="https://github.com/user-attachments/assets/300d8092-f4a2-4c98-a419-c2ed95c6d48f" />

Deliverable 1. Screenshot of Root CA’s certificate.
<img width="964" height="503" alt="image" src="https://github.com/user-attachments/assets/8b945866-77e6-458b-8e9f-f7604ef3f69a" />

***

### Installing a Sub-ordinate CA

On mgmt01, you are going to create a Subordinate CA (Sub-CA), which is lower in hierarchy than the Root CA. You’ll use the Sub-CA to actually issue certs; Root CAs are used to create Sub-CAs. The process starts off similarly by adding the AD CS role, selecting the CA & CA Web Enrollment services, and leaving the IIS role configs as default. Once the installation is complete, continue to Configure AD CS. 

This should also look familiar using the -adm account, selecting both the CA and CA Web Enrollment Role Services. Select Enterprise CA setup type, and here select Subordinate CA since it is not the first CA. Create a new private key w/ same crypto specs. There’s a new Cert Request window, since this is a Sub-CA, it is going to create a Cert Request to the Root CA which is the Sub-CA’s parent CA (here’s that “Web of Trust” being built).

* mgmt01 > server manager > all servers > mgmt01 > add roles and features > server roles > AD CS role (first one) > roles are CA and CA Enrollment Web Service 
* Configure Active Directory Certificate Services on the destination server > CA and CA Enrollment Web Service (do one and then the other if there's an error) > Enterprise CA > Sub CA > Create New Key > SHA512 4096 bits > leave name as is > request cert from parent CA (ad01)
***

### Configuring Certs

On the Sub-CA, you are going to create a custom cert from a cert template to set it up for auto enrollment. Opening its CA console, right-click Cert Templates to manage them. Yes … There are plenty of Cert Templates to choose from. 

Instead of modifying an existing Cert Temp, you are going to duplicate one. Duplicating the User Template, name the new template “Champ Lab User”, and edit to add the extension for Smart Card Logon. Since we do not have email in our infra, remove email references from “Champ Lab User”’s Subject Name. Before closing the Cert Template Console, modify the template’s Security to allow Authenticated Users Read + Enroll + Autoenroll permissions.
