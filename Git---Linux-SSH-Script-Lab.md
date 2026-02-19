# Lab 05 — Git & Linux SSH Hardening

## Part 1 — Git Setup and Workflow

### Installing Git on docker01

On the Ubuntu-based docker01 machine, install Git with:

```bash
apt-get install git
```

---

### Cloning the Repository

Clone your GitHub repository to docker01, substituting your own username, email, and repo URL:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO
git config --global user.name "YOUR_USERNAME"
git config --global user.email "your.email@example.com"
```

---

### Creating a Directory Structure

Inside the cloned repo, create an organized directory structure to capture configuration files and scripts. This makes the repo genuinely useful as a reference going forward, not just a wiki host.

```bash
mkdir -p linux/scripts
mkdir -p linux/public-keys
mkdir mgmt01
```

Create test files inside each directory

---

### Add, Commit, and Push

Stage and push your new directory structure to GitHub:

```bash
git add .
git commit -m "initial directory structure"
git push
```

---

### Troubleshooting: Password Authentication Is Disabled

GitHub deprecated password-based `git push`. If the push fails, you need to set up a Personal Access Token

Steps to generate a PAT:
1. Go to GitHub → Settings → Developer Settings
2. Select Personal Access Tokens → Tokens (classic)
3. Fill in the required scopes (all except delete repositories)
4. Save the token — you'll only see it once

Update your remote URL to embed your credentials:

```bash
git remote -v   # check current URL first

git remote set-url origin https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
```

Once the remote URL is updated, push normally:

```bash
git add .
git push
```


---

### Recovering Deleted Files with `git checkout`

Once files are pushed, you can always recover them if deleted locally. Delete `README.md` from your local repo on docker01, then restore it:

```bash
rm README.md
git checkout README.md
```
---

## Git on Windows (mgmt01)

### Installing Git for Windows

Install the 64-bit version of Git on mgmt01 using default options. After installation, release notes can be found at:

```
C:\Program Files\Git\ReleaseNotes.html
```

---

### Cloning the Repo on mgmt01

Open Git Bash and clone your repo

---

### Modifying the Repo from mgmt01

Create a `mgmt01` directory in your local repo with a `README.md` file:

```bash
cd ~/Desktop/YOUR_REPO_NAME
hostname                        # verify which machine you're on
mkdir mgmt01
cd mgmt01
echo hostname >> README.md      # this literally writes "hostname" as a string
```

Commit and push:

```bash
git add .
git commit -m "added a readme"
git push
```

---

### Fixing the `echo hostname` Mistake

The previous step wrote the literal string `hostname` into the README instead of the actual hostname value. Fix it with command substitution:

```bash
echo $(hostname) >> README.md
```

Recommit and push with an honest commit message:

```bash
git add .
git commit -m "oops"
git push
```

---

### Syncing docker01 with `git pull`

After pushing from mgmt01, the local repo on docker01 is out of date. Pull the latest changes to sync it:

```bash
cd YOUR_REPO_NAME
git pull
```

---

## Part 2 — Hardening SSH

### Setup on web01

Connect to web01 via PuTTY, then install Git and clone your repo:

```bash
sudo yum install git
sudo git clone https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
```

---

### Organizing the Repository

Inside your repo on web01, create the directory structure for the SSH hardening script:

```bash
mkdir -p linux/scripts
mkdir -p linux/public-keys
```

Then create an empty `secure-ssh.sh` script file in `linux/scripts/`.

Add, commit, and push (using `sudo` on web01):

```bash
sudo git add .
sudo git commit -m "added secure-ssh.sh structure"
sudo git push
```

### Deliverable 6
Screenshot showing your `secure-ssh.sh` file visible in the GitHub repository.

---

### Generating an RSA Key Pair on web01

>   Only the public key goes in the repo. Never commit your private key (`id_rsa`). 

Generate the key pair with no passphrase:

```bash
ssh-keygen -t rsa -C "sys265"
```

Copy **only** the public key into your local repo under `linux/public-keys/`:

```bash
# Make sure you're in the linux/public-keys directory first
sudo cp ~/.ssh/id_rsa.pub .
```

Commit and push:

```bash
sudo git add .
sudo git commit -m "added web01 public key"
sudo git push
```

---

### Manually Creating a Passwordless SSH User on docker01

Pull the latest changes on docker01 to get the public key:

```bash
cd YOUR_REPO_NAME
git pull
```

Manually create a user (`sys265`) that can only authenticate via RSA key:

```bash
sudo useradd -m -d /home/sys265 -s /bin/bash sys265
sudo mkdir /home/sys265/.ssh
sudo cp linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
sudo chmod 700 /home/sys265/.ssh
sudo chmod 600 /home/sys265/.ssh/authorized_keys
sudo chown -R sys265:sys265 /home/sys265/.ssh
```

Test the passwordless login from web01:

```bash
ssh sys265@docker01_IP
```

---

### Writing the `secure-ssh.sh` Script

The goal is to automate the manual steps above. The script accepts a username as a parameter and sets up that user with RSA-only authentication. 

Navigate to the `linux/scripts/` directory inside your repo and populate `secure-ssh.sh` with your script. Then run it:

```bash
sudo ./secure-ssh.sh (username here)
```

---

## Key Takeaways

- Git is most useful when it's tracking actual config files and scripts, not just documentation
- GitHub no longer accepts password authentication, Personal Access Tokens are required for `git push`
- The `add → commit → push` and `pull` cycle keeps repositories in sync across multiple machines
- SSH key-based authentication is more secure than passwords, and can be fully automated via shell script
- Never commit private keys or real credentials to any repository
