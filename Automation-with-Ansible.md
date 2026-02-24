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