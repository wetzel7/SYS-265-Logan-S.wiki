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

Since it is the first CA. Create a new private key; SHA512 at 4096-bit key length is fairly strong. Specify a Common Name which identifies you. Specify 7 years for the validity period (lucky number and all). 