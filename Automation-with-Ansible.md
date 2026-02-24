## Setup

> A VM preparation script was used for initial setup:  
> [vmPrepareScript.sh](https://github.com/wetzel7/utilityScripts/blob/main/bash/vmPrepareScript.sh)

### IP Assignments

| Hostname | IP Address |
|----------|-----------|
| `controller` | `10.0.5.90` |
| `ansible1` | `10.0.5.91` |
| `ansible2` | `10.0.5.92` |

### Netplan Configuration (Ubuntu)

```yaml
network:
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 10.0.5.90/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses: [10.0.5.5]
        search:
          - logan.local
```

---

## Linux Account Setup

### Accounts Required

| Host | Accounts |
|------|---------|
| `controller` | Named sudo user (your name) + `deployer` sudo user |
| `ansible1` | `deployer` sudo user |
| `ansible2` | `deployer` sudo user |

> All `deployer` accounts should share the same password.

### Creating the Deployer Account (Ubuntu)

```bash
sudo useradd deployer && sudo passwd deployer && sudo usermod -aG sudo deployer
```

### Creating the Deployer Account (Rocky Linux)

```bash
# Use 'wheel' group instead of 'sudo' on Rocky
sudo useradd deployer
sudo passwd deployer
sudo usermod -aG wheel deployer
```

> On the Rocky VMs in this lab, the `deployer` account already existed — only the password was set and the account was added to `wheel`.

### Create Home Directory (if missing)

```bash
sudo mkdir /home/deployer/
```

---

## Regular Host Preparation

Prepare all standalones as previously onboarded Linux hosts (DNS registration mainly).

---

## Flight Check — Deliverable 1

**Deliverable 1:** Screenshot of an SSH session from `mgmt01` to `controller`, showing:
- A DNS lookup for `controller` against `ad01`
- A ping to `ansible1`
- A ping to `ansible2`
- A ping to `champlain.edu`

```bash
nslookup controller-logan ad01-logan
ping -c1 ansible01-logan
ping -c1 ansible02-logan
ping -c1 champlain.edu
```

**Expected output:**
- DNS resolves `controller-logan.logan.local → 10.0.5.90`
- All pings succeed with 0% packet loss
<img width="870" height="625" alt="image" src="https://github.com/user-attachments/assets/46ac29dd-09eb-4eaa-8d7a-f9bcc6e3a1e7" />

---

## Deployer User — Deliverable 2

**Deliverable 2:** While logged in as your named sudo user, switch to `deployer` and provide a screenshot.

```bash
sudo su - deployer
```
<img width="533" height="102" alt="image" src="https://github.com/user-attachments/assets/83d575ba-5f81-4218-8664-bcddbb47ebfa" />

---

## Installing Ansible — Deliverable 3

**Deliverable 3:** Install Ansible on the controller and confirm the version.

```bash
sudo apt install ansible sshpass python3-paramiko
ansible --version
```

**Expected output includes:**
```
ansible [core 2.16.x]
  config file = None
  ...
  python version = 3.12.x
```
<img width="777" height="162" alt="image" src="https://github.com/user-attachments/assets/94e25787-ff43-45f4-8602-048bcf81a0c1" />

---
## Sudoers Configuration

Create `/etc/sudoers.d/sys265` on **all Linux systems** to allow `deployer` passwordless sudo elevation.

```bash
sudo nano /etc/sudoers.d/sys265
```

File contents:

```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

>  It's safer to create a file in `/etc/sudoers.d/` than to modify `/etc/sudoers` directly as it is easier to script

---

## SSH Key Setup — Deliverable 4

Goal: Enable passwordless SSH with RSA key authentication from `deployer@controller` to `deployer@ansible1` and `deployer@ansible2`.

### Generate RSA Keypair (as deployer on controller)

```bash
ssh-keygen -t rsa -C "sys265"
```

> Use a passphrase to protect the private key.

### Copy Public Key to Managed Hosts

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-logan
ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible02-logan
```

### Load Key into ssh-agent (to avoid repeated passphrase prompts)

```bash
eval $(ssh-agent)
ssh-add -t 14400
```

> `ssh-add -t 14400` caches the decrypted key for **4 hours** (14400 seconds), so you only need to enter your passphrase once per session.

**Deliverable 4:** Screenshot showing passwordless SSH login and passwordless `sudo -i` elevation to root on both `ansible1` and `ansible2`.

<img width="722" height="446" alt="image" src="https://github.com/user-attachments/assets/1b4c7d43-3189-4962-b55b-34485178d706" />



## First Ansible Run — Deliverable 5


### Directory Structure



```bash
mkdir -p .ansible/roles
cd .ansible
```


### Create the Inventory File


```bash
echo ansible01-logan >> inventory.txt
echo ansible02-logan >> inventory.txt
cat inventory.txt
```


### Run the Ansible Ping Module


```bash
ansible all -m ping -i inventory.txt
```


### Ad-Hoc Commands


**Deliverable 5:** Run an ad-hoc command other than `id`. Example using `uptime`:


```bash
ansible all -a "uptime" -i inventory.txt
```
Other useful ad-hoc examples:


```bash
ansible all -a "id" -i inventory.txt
ansible all -a "hostname" -i inventory.txt
ansible all -a "df -h" -i inventory.txt
```

<img width="931" height="160" alt="image" src="https://github.com/user-attachments/assets/4bc50a6e-b24f-4d8b-ae9d-5d594ff5dee6" />

---

## Webmin Playbook — Deliverable 6

### Update Inventory with Groups


Add a `[webmin]` group targeting `ansible2`:

```ini
ansible01-logan
[webmin]
ansible02-logan
```


Test ping against just the webmin group:


```bash
ansible webmin -m ping -i inventory.txt
```


### Install the Ansible Galaxy Role


> The original `semuadmin.webmin` role was deprecated. This lab used the `Avery-Luther/rockywebmin` role instead:  
> [Avery-Luther/rockywebmin on Galaxy](https://galaxy.ansible.com/ui/standalone/roles/Avery-Luther/rockywebmin/documentation/)

```bash
ansible-galaxy install semuadmin.webmin -p roles/
# or for the updated role:
ansible-galaxy install Avery-Luther.rockywebmin -p roles/
```


### Create the Webmin Playbook


`roles/webmin.yml`:


```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
    - Avery-Luther.rockywebmin
  tasks:
    - name: add firewall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
```


> The supplementary `tasks` section was added to handle the role not properly managing the CentOS/Rocky firewall.


### Run the Playbook


```bash
ansible-playbook -i inventory.txt roles/webmin.yml
```


**Deliverable 6:** Screenshot of the Webmin web interface logged in as `root` at `https://ansible2-yourname.yourname.local:10000`

<img width="925" height="553" alt="image" src="https://github.com/user-attachments/assets/e541bfdb-e15c-432e-ae82-69f61f0eb3e1" />

---

## Ansible Galaxy Role — Deliverable 7 & 8


**Deliverable 7:** Deploy a different Ansible Galaxy role to `ansible1`.

<img width="923" height="571" alt="image" src="https://github.com/user-attachments/assets/c0c71f32-2a28-435d-ab27-aba79e7c0798" />


For this task, a custom LAMP stack role from a previous semester's SYS255 final project was reused:  
[wetzel7/lamp_stack on Galaxy](https://galaxy.ansible.com/ui/standalone/roles/wetzel7/lamp_stack/)


```bash
ansible-galaxy install wetzel7.lamp_stack -p roles/
```


Create a playbook for it targeting `ansible1` and run it:


```bash
ansible-playbook -i inventory.txt roles/lamp.yml
```


**Deliverable 8:** Screenshot from a browser on a remote client showing the deployed web service (LAMP Stack test page with guestbook) accessible at `http://ansible01-logan.logan.local`.

<img width="750" height="774" alt="image" src="https://github.com/user-attachments/assets/7354ea4f-9892-4c33-bfea-c2df31e16b9d" />


---
## Windows Automation


### Preparing MGMT01 for Ansible

#### Install & Enable OpenSSH Server on mgmt01 (PowerShell as Administrator)


```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```


#### Set PowerShell as the Default SSH Shell


```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true


New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```


### SSH into mgmt01 — Deliverable 9


From `controller`:


```bash
ssh logan.savage-adm@logan.local@mgmt01-logan
```


**Deliverable 9:** Screenshot showing a successful SSH login landing in a **PowerShell prompt** on mgmt01.

<img width="744" height="259" alt="image" src="https://github.com/user-attachments/assets/a8969e8a-fbea-47d4-88e6-6c46164c6872" />

### Update Inventory for Windows


Add a `[windows]` group and its connection variables:


```ini
ansible01-logan
[webmin]
ansible02-logan
[windows]
mgmt01-logan
[windows:vars]
ansible_shell_type=powershell
```


### Run win_ping — Deliverable 10


```bash
ansible windows -i inventory.txt -m win_ping -u logan.savage-adm@logan.local --ask-pass
```


**Deliverable 10:** Screenshot showing `mgmt01-logan | SUCCESS => { "ping": "pong" }`.

<img width="925" height="135" alt="image" src="https://github.com/user-attachments/assets/8b80b95e-9c60-4ccd-9057-ded2759770ed" />

### Add wks01 — Deliverable 11


For `wks01`, SSH host key checking may cause a failure. Fix options:


**Option A:** SSH into wks01 first to accept the fingerprint:
```bash
ssh wks01-logan
```


**Option B:** Disable host key checking via `ansible.cfg`:
```ini
[defaults]
host_key_checking = false
```


For wks01 specifically, WinRM was used instead of SSH. Update inventory with per-host connection args:


```ini
ansible01-logan
[webmin]
ansible02-logan
[windows]
mgmt01-logan
wks01-logan ansible_winrm_transport=ntlm ansible_connection=winrm ansible_port=5985
[windows:vars]
ansible_shell_type=powershell
```


**Deliverable 11:** Screenshot showing successful `win_ping` on both `wks01-logan` and `mgmt01-logan`.

<img width="937" height="221" alt="image" src="https://github.com/user-attachments/assets/afd4cade-5a29-4af6-8de4-3acc86c1a2a2" />


## Software Deployment with win_chocolatey — Deliverables 12 & 13


> The public Chocolatey servers rate-limit connections. If you get a failure, wait before retrying.


### Create the Windows Software Playbook


`roles/windows_software.yml`:


```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox and 7zip
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```


### Run the Playbook


```bash
ansible-playbook -i inventory.txt roles/windows_software.yml -u logan.savage-adm@logan.local --ask-pass
```


**Deliverable 12:** Screenshot showing the successful playbook run with software installed on the Windows hosts.

<img width="937" height="301" alt="image" src="https://github.com/user-attachments/assets/37d59c76-11cd-462d-a29c-2dc95f328fc0" />


### Verify Installed Packages


From an SSH session to `mgmt01`:


```powershell
C:\ProgramData\chocolatey\bin\choco.exe list
```


**Deliverable 13:** Screenshot showing `choco list` output with `notepadplusplus`, `firefox`, `7zip`, and related packages listed.

<img width="694" height="375" alt="image" src="https://github.com/user-attachments/assets/dda34ece-7107-49bf-b28a-364a9a8d19cb" />


---


## Inventory File Reference


Final `inventory.txt`:


```ini
ansible01-logan
[webmin]
ansible02-logan
[windows]
mgmt01-logan
wks01-logan ansible_winrm_transport=ntlm ansible_connection=winrm ansible_port=5985
[windows:vars]
ansible_shell_type=powershell
```


---


## Playbook Reference


### ansible.cfg


```ini
[defaults]
host_key_checking = false
```


### roles/webmin.yml


```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
    - Avery-Luther.rockywebmin
  tasks:
    - name: add firewall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
```


### roles/windows_software.yml


```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```


---

