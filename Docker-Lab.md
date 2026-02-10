## Docker01 Configuration

The new VM on your system will be CLI Ubuntu, so new commands will be required to do things we have done previously

You will need to figure out how to:
* use netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* update hostname, host file

### Netplan:
1. ubuntu uses a yaml config file for IP routing, so by navigating to /etc/netplan/
2. when in the directory, run ls to view the name of the config file
3. use sudo vim to edit the file with yaml formatting to add configuration for the interface your VM has
```yaml
network:
    version: 2
    renderer: networkd
    ethernets:
        ens18:
          dhcp4: false
          addresses:
              - 10.0.5.12/24
          nameservers:
              search: [logan.local]
              addresses: [10.0.5.5]
          routes:
              - to: default
              - via: 10.0.5.2
```
4. Using sudo netplan apply you can lock in your configuration

### Hostname (cloud.cfg, hostname, host file)
1. Navigate to /etc/cloud 
2. Using sudo vim cloud.cfg edit the configuration file to preserve hostname
3. cd .. and ls
4. seeing the file hostname, sudo vim and change the one line in the file to docker01-logan
5. do the same for the hosts file

### Misc Configuration Pre Lab stuff
* DNS records
* Named sudo user
> same as rocky except different user groups, use ID on admin account to figure it out (sudo group 27)
* Disable remote root SSH

### Docker Install
> Done from mgmt01 ssh into docker01

#### Step 1 — Installing Docker

Update existing packages:
```bash
sudo apt update
```

Install prerequisite packages:
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

Add Docker's official GPG key:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Add Docker repository to APT sources:
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```

Verify installation source:
```bash
apt-cache policy docker-ce
```

Install Docker:
```bash
sudo apt install docker-ce
```

Check Docker status:
```bash
sudo systemctl status docker
```

#### Step 2 — Executing Docker Without Sudo (Optional)

Add your user to the docker group:
```bash
sudo usermod -aG docker ${USER}
```

Apply group membership (log out and back in, or run):
```bash
su - ${USER}
```

Verify group membership:
```bash
groups
```
### Install Docker-Compose

Complete Step 1 to install docker-compose.
```bash
# Download docker-compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Make it executable
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker-compose --version
```
### Hello SYS-265

The following command pulls down an Arch Linux based docker image, invokes it in a container, and runs `/bin/echo "HELLO SYS-265 SNOWY DAYS"` before deleting the container.
```bash
docker run --rm archlinux /bin/echo "HELLO SYS-265 SNOWY DAYS"
```

### Dockerized Wordpress

In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation including the operating system, software and database dependencies.

### Create WordPress Directory
```bash
mkdir ~/wordpress
cd ~/wordpress
```

### Create docker-compose.yml
```bash
nano docker-compose.yml
```

Add the following content:
```yaml
services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8080:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress

volumes:
  db_data:
```

Save and exit (Ctrl+X, Y, Enter)

### Start WordPress Containers
```bash
docker-compose up -d
```

### Allow Port Through Firewall
```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

### Access WordPress

Open a browser and navigate to: `http://docker01-yourname:8080`

Complete the WordPress installation through the web interface.
### Resources used:

https://people.ubuntu.com/~slyon/netplan-docs/examples/#using-dhcp-and-static-addressing

https://cloudinit.readthedocs.io/en/latest/reference/yaml_examples/update_hostname.html

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

### Reflection 

During this lab what I learned from the demonstration is that Docker is an incredibly powerful tool to be able to spin up instances of servers/stacks in minutes or seconds. Using Docker we created a wordpress server in the time it took us to write the compose file and run the run command, which is really incredible as opposed to setting up a full stack for a server using multiple VMs or multiple daemons on one VM.