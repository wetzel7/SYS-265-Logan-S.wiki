# SYS265 Prometheus & Loki Installation and Configuration Guide

**Lab Environment Overview**

This guide provides step-by-step instructions to build a complete monitoring and logging stack using Prometheus and Grafana Loki across a mixed-OS lab environment.

**Network Details**

**Subnet:** 10.0.5.0/24

**Gateway/Firewall (pfSense):** 10.0.5.2

**ad01 (Windows Server 2022 Standard):** 10.0.5.5

**mgmt01 (Windows Server 2022 Standard):** 10.0.5.10

**nmon01 (Rocky Linux 9.7):** 10.0.5.11 — *Central monitoring server*

**wks01 (Windows 11 Pro):** 10.0.5.150

**web01 (Rocky Linux 9.7):** 10.0.5.200

**Service Ports**

**Prometheus:** TCP 9090

**Grafana:** TCP 3000

**Loki:** TCP 3100

**Promtail HTTP:** TCP 9080

**Linux node_exporter:** TCP 9100

**Windows windows_exporter:** TCP 9182

# Part 1: nmon01 (Rocky Linux 9.7, 10.0.5.11) – Monitoring Server

All commands below are executed on nmon01 as a user with sudo privileges.

## 1.1 System Preparation

Update the system and install necessary utilities:

```bash
sudo dnf -y update
sudo dnf -y install vim wget curl tar
```

<img width="727" height="254" alt="{DF506988-5043-44B4-B2B5-7EEB4DBB33E3}" src="https://github.com/user-attachments/assets/654cee00-ad43-4438-834e-92e2cee19f21" />

Create the monitoring directory structure:

```bash
sudo mkdir -p /opt/monitoring
sudo chown "USER" /opt/monitoring
cd /opt/monitoring
```

<img width="428" height="80" alt="{9EF0FD75-227A-4222-ABE2-ACEB5A8BA8E1}" src="https://github.com/user-attachments/assets/8f676a05-561b-478d-8ae4-467f047ceaf5" />

## 1.2 Install Prometheus

Create dedicated system user for Prometheus:

```bash
sudo useradd --no-create-home --shell /sbin/nologin prometheus
```

Create Prometheus directories with proper ownership:

```bash
sudo mkdir -p /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /etc/prometheus /var/lib/prometheus
```
<img width="658" height="42" alt="{6D534674-5740-447C-A436-D4061BAE63A5}" src="https://github.com/user-attachments/assets/8b97728f-a9a6-4d65-a410-cafffd214d89" />

Download Prometheus v2.48.1 (or latest from ):

```bash
cd /opt/monitoring
wget https://github.com/prometheus/prometheus/releases/download/v3.9.1/prometheus-3.9.1.linux-amd64.tar.gz
tar -xvzf prometheus-3.9.1.linux-amd64.tar.gz
mv prometheus-3.9.1.linux-amd64 prometheus
```
<img width="851" height="449" alt="{E202CCA2-DF7A-45CD-8C4B-972CA55C6C25}" src="https://github.com/user-attachments/assets/ad097cb6-3ff2-4c5d-a603-02e0ac23c7c1" />
<img width="510" height="114" alt="{BDDAF6A8-BFE4-44FC-ACFF-0AC9CAAA9BFC}" src="https://github.com/user-attachments/assets/7e2f3995-e10d-4bb2-bc25-2c5623bb9921" />

Copy Prometheus binaries to PATH:

```bash
sudo cp prometheus/prometheus /usr/local/bin/
sudo cp prometheus/promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
```
<img width="719" height="95" alt="{F5E45515-4D68-4C75-A498-D599D1F68D4E}" src="https://github.com/user-attachments/assets/051280e3-905e-408c-85b9-e32e3cc806d8" />

## 1.3 Configure Prometheus

Create the Prometheus configuration file:

```bash
sudo vim /etc/prometheus/prometheus.yml
```

Paste the following configuration. This config defines scrape jobs for Prometheus itself, Linux nodes, and Windows exporters:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['10.0.5.11:9090']
  
  - job_name: 'linux_node_exporter'
    static_configs:
      - targets:
          - '10.0.5.11:9100'    # rmon01
          - '10.0.5.200:9100'   # web01
  
  - job_name: 'windows_exporter'
    static_configs:
      - targets:
          - '10.0.5.5:9182'     # ad01
          - '10.0.5.10:9182'    # mgmt01
          - '10.0.5.158:9182'   # wks01
```
Validating Syntax:

```bash
sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
sudo /usr/local/bin/promtool check config /etc/prometheus/prometheus.yml
```
<img width="672" height="76" alt="{711D2102-EB63-4E14-ADB1-C635B6A0C98B}" src="https://github.com/user-attachments/assets/6de8e776-6e91-4490-9fc3-ecec5f4cc6b6" />

## 1.4 Create Prometheus Systemd Service

Create the systemd service file:

```bash
sudo vim /etc/systemd/system/prometheus.service
```

Paste:

```ini
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target
[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus
[Install]
WantedBy=multi-user.target
```

Enable and start Prometheus:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

Verify Prometheus is running:

```bash
curl http://localhost:9090/-/healthy
```
<img width="834" height="362" alt="{634B2EE7-9091-403F-A690-F0CA165EC3AC}" src="https://github.com/user-attachments/assets/9d2cd2a3-3677-4323-9f1c-7c78aca8013a" />

## 1.5 Install Linux node_exporter on nmon01

Create node_exporter system user:

```bash
sudo useradd -M -r -s /sbin/nologin node_exporter
```

Download and install node_exporter v1.7.0:

```bash
cd /opt/monitoring
 wget https://github.com/prometheus/node_exporter/releases/download/v1.10.2/node_exporter-1.10.2.linux-amd64.tar.gz
tar -xf node_exporter-1.10.2.linux-amd64.tar.gz
 sudo mv node_exporter-1.10.2.linux-amd64/node_exporter /usr/local/bin/
 sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```
<img width="840" height="55" alt="{107FF808-94BE-48F3-B415-4F9A3731A788}" src="https://github.com/user-attachments/assets/49e67028-6fa4-4b54-95ae-8f3e79997fc3" />

Create the systemd service:

```bash
sudo vim /etc/systemd/system/node_exporter.service
```

Paste:

```ini
[Unit]
Description=Node Exporter
After=network.target
[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target
```
<img width="838" height="220" alt="{338A1864-17C1-459E-82AB-0DD1C2950F89}" src="https://github.com/user-attachments/assets/c9bf8413-aba2-42de-afad-c3654e6f5875" />

Enable and start node_exporter:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter
```
<img width="841" height="245" alt="{908C4F12-A38C-4759-9773-1F448850D078}" src="https://github.com/user-attachments/assets/36ec5f6e-af77-44ab-898d-52fa88a78e58" />

Configure firewall to allow node_exporter port 9100:

```bash
sudo firewall-cmd --add-port=9100/tcp --permanent
sudo firewall-cmd --reload
```
<img width="545" height="78" alt="{D6ECF6C8-9020-4650-9F12-DF17869526F4}" src="https://github.com/user-attachments/assets/70977395-a276-42e9-8757-d6c576875481" />

Test locally:

```bash
curl http://localhost:9100/metrics | head -20
```
<img width="849" height="372" alt="{8B0549FC-1A8F-4D90-89B2-41D47FFCD80E}" src="https://github.com/user-attachments/assets/9941d9e1-1116-4cd1-9e9b-17dc676ac3cc" />

## 1.6 Install Grafana on nmon01

Add the Grafana repository:

```bash
cd /opt/monitoring
wget -q -O gpg.key https://rpm.grafana.com/gpg.key
sudo rpm --import gpg.key
sudo vim /etc/yum.repos.d/grafana.repo
```

Paste:
```
[grafana]
name=grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
exclude=*beta*
```
<img width="425" height="211" alt="image" src="https://github.com/user-attachments/assets/ef9dec3c-4029-4426-9b70-56bebd05ee0c" />

Install Grafana:

```bash
sudo dnf install -y grafana
```
<img width="1361" height="768" alt="image" src="https://github.com/user-attachments/assets/d028c0c8-93e3-4312-82fe-a15a8a6a4d09" />

Enable and start Grafana:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server
```
<img width="1165" height="476" alt="image" src="https://github.com/user-attachments/assets/d99c9e3a-5052-4df4-b820-ab9a8de69d5f" />

Configure firewall for Grafana (port 3000):

```bash
sudo firewall-cmd --add-port=3000/tcp --permanent
sudo firewall-cmd --reload
```
<img width="998" height="56" alt="image" src="https://github.com/user-attachments/assets/cd09c3f5-e468-43e2-ae82-96ff9e2d5721" />

Grafana is now accessible at http://10.0.5.11:3000 with default credentials:

**Username:** admin

**Password:** admin

## 1.7 Install Loki on nmon01

Install Loki and Promtail packages:

```bash
sudo dnf install -y loki promtail
```
<img width="1165" height="339" alt="image" src="https://github.com/user-attachments/assets/6e1d4106-4c30-432d-8592-4fea4dc20af8" />

Create necessary directories with proper ownership:

```bash
sudo mkdir -p /var/lib/loki/{index,cache,chunks,compactor}
sudo chown -R loki:loki /var/lib/loki
```

Edit Loki configuration:

```bash
sudo vim /etc/loki/config.yml
```

Paste the following minimal single-node configuration:

```yaml
auth_enabled: false

server:
http_listen_port: 3100

ingester:
lifecycler:
address: 127.0.0.1
ring:
kvstore:
store: inmemory
replication_factor: 1
final_sleep: 0s
chunk_idle_period: 5m
max_chunk_age: 1h
chunk_target_size: 1536000
chunk_retain_period: 30s
max_transfer_retries: 0

schema_config:
configs:
 - from: 2020-10-24
store: boltdb-shipper
object_store: filesystem
schema: v11
index:
prefix: index_
period: 24h
storage_config:
boltdb_shipper:
active_index_directory: /var/lib/loki/index
cache_location: /var/lib/loki/cache
shared_store: filesystem
filesystem:
directory: /var/lib/loki/chunks

compactor:
working_directory: /var/lib/loki/compactor
shared_store: filesystem
compactor_ring:
kvstore:
store: inmemory

limits_config:
ingestion_rate_mb: 4
ingestion_burst_size_mb: 6
max_cache_freshness_per_query: 10m

querier:
query_ingesters_within: 2h
```

Enable and start Loki:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now loki
sudo systemctl status loki
```
<img width="1162" height="424" alt="image" src="https://github.com/user-attachments/assets/4703071b-2d88-43fa-9416-c4b3c3ac9c44" />

Configure firewall for Loki (port 3100):

```bash
sudo firewall-cmd --add-port=3100/tcp --permanent
sudo firewall-cmd --reload
```

## 1.8 Install and Configure Alloy on nmon01 (skip for now, doesnt work)

**Installing alloy and plugins**

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://rpm.grafana.com
sudo dnf install -y alloy
```

Enabling alloy

```bash
sudo systemctl enable alloy
```

Configuring Alloy

Enter:

```bash
sudo vim /etc/alloy/config.alloy
```

Type:

```hcl
logging {
level = "info"
}
loki.write "default" {
endpoint {
url = "http://nmon01-jacob:3100/loki/api/v1/push"
}
}
loki.source.journal "systemd" {
labels = {
computer = "nmon01-jacob.jacob.local",
job      = "system",
}
forward_to = [loki.write.default.receiver]
}
Start alloy:
```

```bash
sudo alloy validate /etc/alloy/config.alloy
sudo systemctl start alloy
sudo systemctl status alloy
```

# Part 2: web01 (Rocky Linux 9.7, 10.0.5.200) – Linux Client

web01 is a Rocky Linux 9.7 host that will send metrics and logs to nmon01.

## 2.1 Install node_exporter on web01

SSH to web01 (10.0.5.200) as a sudo user.

```bash
sudo dnf -y update
sudo dnf -y install vim wget curl tar
```

Create node_exporter system user:

```bash
sudo useradd -M -r -s /sbin/nologin node_exporter
```

Download and install node_exporter:

```bash
sudo mkdir -p /opt/monitoring
cd /opt/monitoring
sudo wget https://github.com/prometheus/node_exporter/releases/download/v1.10.2/node_exporter-1.10.2.linux-amd64.tar.gz
sudo tar -xf node_exporter-1.10.2.linux-amd64.tar.gz
 sudo mv node_exporter-1.10.2.linux-amd64/node_exporter /usr/local/bin/
 sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

Create systemd service:

```bash
sudo vim /etc/systemd/system/node_exporter.service
```

Paste:

```ini
[Unit]
Description=Node Exporter
After=network.target
[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target
```

Enable and start node_exporter:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter
```

Configure firewall to allow port 9100:

```bash
sudo firewall-cmd --add-port=9100/tcp --permanent
sudo firewall-cmd --reload
```

Verify node_exporter is accessible:

```bash
curl http://localhost:9100/metrics | head -20
```

## 2.2 Install Alloy on web01

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://rpm.grafana.com
sudo dnf install -y alloy
sudo systemctl enable alloy
sudo vim /etc/alloy/config.alloy
```

```hcl
logging {
level = "info"
}
loki.write "default" {
endpoint {
url = "http://nmon01:3100/loki/api/v1/push"
}
}
loki.source.journal "systemd" {
labels = {
computer = "web01-jacob.jacob.local",
job      = "system",
}
forward_to = [loki.write.default.receiver]
}
Start alloy:
```

```bash
sudo systemctl start alloy
sudo systemctl status alloy
```

# Part 3: Windows Servers – ad01, mgmt01, wks01

The Windows hosts (ad01 10.0.5.5, mgmt01 10.0.5.10, wks01 10.0.5.150) will use windows_exporter for metrics and Promtail for logs.

Windows Monitoring Setup Guide

Installing Chocolatey, Windows Exporter, and Grafana Alloy

```hcl
Note: Grafana Alloy (v1.12.0) replaces Promtail for Windows log collection. Alloy has native loki.source.windowsevent support for better Windows Event Logs integration.
```

## 3.1 ad01 – Install Chocolatey

Log in to ad01

Open PowerShell as Administrator

Run the following to install Chocolatey:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force;
[System.Net.ServicePointManager]::SecurityProtocol = 
[System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

Run refreshenv to reload environment variables

## 3.2 ad01 – Install windows_exporter

In the same PowerShell Admin window on ad01:

Install windows_exporter:

```powershell
choco install prometheus-windows-exporter.install -y
```

Verify the service is running:

```powershell
Get-Service windows_exporter
Start-Service windows_exporter
```

Add firewall rule for port 9182:

```powershell
New-NetFirewallRule -DisplayName "Prometheus windows_exporter" -Direction Inbound -Protocol TCP -LocalPort 9182 -Action Allow
```

Test windows_exporter locally:

```powershell
Invoke-WebRequest http://localhost:9182/metrics -UseBasicParsing
```

## 3.3 ad01 – Install Grafana Alloy and NSSM

On ad01, in PowerShell Admin:

Create the Alloy directory:

```powershell
New-Item -ItemType Directory -Path C:\alloy -Force
```

Download Grafana Alloy (v1.12.0):

```powershell
Invoke-WebRequest -Uri "https://github.com/grafana/alloy/releases/download/v1.12.2/alloy-windows-amd64.exe.zip" -OutFile "C:\alloy\alloy.zip"
Expand-Archive -Path C:\alloy\alloy.zip -DestinationPath C:\alloy\ -Force
```

Verify installation:/ci/nssm-2.24-101-

```
C:\alloy\alloy-windows-amd64.exe --version
```

Download NSSM (Non-Sucking Service Manager) v2.24-101:

```powershell
Invoke-WebRequest -Uri "https://nssm.cc/release/nssm-2.24.zip" -OutFile "C:\alloy\nssm.zip"
Expand-Archive -Path C:\alloy\nssm.zip -DestinationPath C:\alloy\ -Force
```

## 3.4 ad01 – Configure Grafana Alloy

Create the Alloy configuration file:

```hcl
loki.source.windowsevent "application" {
eventlog_name = "Application"
forward_to = [loki.write.endpoint.receiver]
}
loki.source.windowsevent "system" {
eventlog_name = "System"
forward_to = [loki.write.endpoint.receiver]
}
loki.write "endpoint" {
endpoint {
url = "http://10.0.5.11:3100/loki/api/v1/push"
}
}
```
<img width="472" height="249" alt="image" src="https://github.com/user-attachments/assets/981b8ab4-429a-4807-be2d-f90ef9051243" />

Test the configuration manually (Ctrl+C to stop after verifying it works):

```
C:\alloy\alloy-windows-amd64.exe run C:\alloy\config.alloy
```

You should see output indicating components are healthy:$con

```hcl
loki.source.windowsevent.application — healthy
loki.source.windowsevent.system — healthy
loki.write.endpoint — healthy
```

Install Alloy as a Windows service using NSSM:

```
C:\alloy\nssm-2.24\win64\nssm.exe install Alloy C:\alloy\alloy-windows-amd64.exe
```

```
C:\alloy\nssm-2.24\win64\nssm.exe set Alloy AppParameters "run C:\alloy\config.alloy"
```

```
C:\alloy\nssm-2.24\win64\nssm.exe start Alloy
```

Verify the service is running:

```powershell
Get-Service Alloy
```

Add firewall rule for Alloy:

```powershell
New-NetFirewallRule -DisplayName "Grafana Alloy" -Direction Inbound -Protocol TCP -LocalPort 12345 -Action Allow
```

## 3.5 mgmt01 – Install Chocolatey

Log in to mgmt01

Open PowerShell as Administrator

Install Chocolatey:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

## 3.6 mgmt01 – Install windows_exporter

In PowerShell Admin on mgmt01:

Install windows_exporter:

```powershell
choco install prometheus-windows-exporter.install -y
```

Verify the service:

```powershell
Get-Service windows_exporter
Start-Service windows_exporter
```

Add firewall rule for port 9182:

```powershell
New-NetFirewallRule -DisplayName "Prometheus windows_exporter" -Direction Inbound -Protocol TCP -LocalPort 9182 -Action Allow
```

Test metrics locally:

```powershell
Invoke-WebRequest http://localhost:9182/metrics -UseBasicParsing
```

## 3.7 mgmt01 – Install Grafana Alloy and NSSM

On mgmt01, in PowerShell Admin:

Create the Alloy directory:

```powershell
New-Item -ItemType Directory -Path C:\alloy -Force
```

Download Grafana Alloy (v1.12.2):

```powershell
Invoke-WebRequest -Uri "https://github.com/grafana/alloy/releases/download/v1.12.2/alloy-windows-amd64.exe.zip" -OutFile "C:\alloy\alloy.zip"
Expand-Archive -Path C:\alloy\alloy.zip -DestinationPath C:\alloy\ -Force
```

Verify installation:

```powershell
Get-ChildItem C:\alloy\alloy-windows-amd64.exe --version
```

Download NSSM:

```powershell
Invoke-WebRequest -Uri "https://nssm.cc/ci/nssm-2.24.zip" -OutFile "C:\alloy\nssm.zip" Expand-Archive -Path C:\alloy\nssm.zip -DestinationPath C:\alloy\ -Force
```

## 3.8 mgmt01 – Configure Grafana Alloy

Create the Alloy configuration file:

```hcl
loki.source.windowsevent "application" {
eventlog_name = "Application"
forward_to = [loki.write.endpoint.receiver]
}
loki.source.windowsevent "system" {
eventlog_name = "System"
forward_to = [loki.write.endpoint.receiver]
}
loki.write "endpoint" {
endpoint {
url = "http://10.0.5.11:3100/loki/api/v1/push"
}
}
```

Test the configuration manually:

```
C:\alloy\alloy-windows-amd64.exe run C:\alloy\config.alloy
```

Install Alloy as a Windows service using NSSM:

```
C:\alloy\nssm-2.24\win64\nssm.exe install Alloy C:\alloy\alloy-windows-amd64.exe
```

```
C:\alloy\nssm-2.24\win64\nssm.exe set Alloy AppParameters "run C:\alloy\config.alloy"
```

```
C:\alloy\nssm-2.24\win64\nssm.exe start Alloy
```

Verify the service:

```powershell
Get-Service Alloy
```

Add firewall rule for Alloy:

```powershell
New-NetFirewallRule -DisplayName "Grafana Alloy" -Direction Inbound -Protocol TCP -LocalPort 12345 -Action Allow
```

## 3.9 wks01 – Install Chocolatey

Log in to wks01

Open PowerShell as Administrator

Install Chocolatey:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

## 3.10 wks01 – Install windows_exporter

In PowerShell Admin on wks01:

Install windows_exporter:

```powershell
choco install prometheus-windows-exporter.install -y
```

Verify service status:

```powershell
Get-Service windows_exporter
Start-Service windows_exporter
```

Add firewall rule for port 9182:

```powershell
New-NetFirewallRule -DisplayName "Prometheus windows_exporter" -Direction Inbound -Protocol TCP -LocalPort 9182 -Action Allow
```

Test metrics:

```powershell
Invoke-WebRequest http://localhost:9182/metrics -UseBasicParsing
```

## 3.11 wks01 – Install Grafana Alloy and NSSM

On wks01, in PowerShell Admin:

Create the Alloy directory:

```powershell
New-Item -ItemType Directory -Path C:\alloy -Force
```

Download Grafana Alloy (v1.12.2):

```powershell
Invoke-WebRequest -Uri "https://github.com/grafana/alloy/releases/download/v1.12.2/alloy-windows-amd64.exe.zip" -OutFile "C:\alloy\alloy.zip"
Expand-Archive -Path C:\alloy\alloy.zip -DestinationPath C:\alloy\ -Force
```

Verify installation:

```powershell
Get-ChildItem C:\alloy\alloy-windows-amd64.exe --version
```

Download NSSM:

```powershell
Invoke-WebRequest -Uri "https://nssm.cc/ci/nssm-2.24.zip" -OutFile "C:\alloy\nssm.zip" Expand-Archive -Path C:\alloy\nssm.zip -DestinationPath C:\alloy\ -Force
```

## 3.12 wks01 – Configure Grafana Alloy

Create the Alloy configuration file:

```hcl
loki.source.windowsevent "application" {
eventlog_name = "Application"
forward_to = [loki.write.endpoint.receiver]
}
loki.source.windowsevent "system" {
eventlog_name = "System"
forward_to = [loki.write.endpoint.receiver]
}
loki.write "endpoint" {
endpoint {
url = "http://10.0.5.11:3100/loki/api/v1/push"
}
}
```

Test the configuration manually:

```
C:\alloy\alloy-windows-amd64.exe run C:\alloy\config.alloy
```

Install Alloy as a Windows service using NSSM:

```
C:\alloy\nssm-2.24\win64\nssm.exe install Alloy C:\alloy\alloy-windows-amd64.exe C:\alloy\nssm-2.24\win64\nssm.exe set Alloy AppParameters "run C:\alloy\config.alloy" C:\alloy\nssm-2.24\win64\nssm.exe start Alloy
```

Verify the service:

```powershell
Get-Service Alloy
```

Add firewall rule for Alloy:

```powershell
New-NetFirewallRule -DisplayName "Grafana Alloy" -Direction Inbound -Protocol TCP -LocalPort 12345 -Action Allow
```

# Part 4: pfSense Firewall Configuration

The pfSense firewall at 10.0.5.2 must allow monitoring traffic between nmon01 and all other hosts.

Go to Firewall > Aliases

Create a new alias (Type: Ports)

Name it something like "Grafana_Ports"

Add ports: 9090, 3000, 3100

Save

Then in your firewall rule, select that alias instead of a single port

Go to Firewall > Aliases

Create a new alias (Type: Hosts)

Name it something like "Node_exporter"

Add hosts: 10.0.5.11, 10.0.5.200

Save

Then in your firewall rule, select that alias instead of a single host

Go to Firewall > Aliases

Create a new alias (Type: Hosts)

Name it something like "Node_exporter"

Add hosts: 10.0.5.5, 10.0.5.10, 10.0.5.150

Save

Then in your firewall rule, select that alias instead of a single host

## 4.1 Required Firewall Rules

Create the following inbound rules on the LAN interface (10.0.5.0/24):

**Rule 1: Allow monitoring traffic to nmon01**

**Protocol:** TCP

**Source:** LAN (10.0.5.0/24)

**Destination:** 10.0.5.11 (nmon01)

**Port Range:** Grafana_Ports

**Action:** Pass

**Rule 2: Allow node_exporter metrics to nmon01**

**Protocol:** TCP

**Source:** 10.0.5.11 (nmon01)

**Destination:** Node_exporter

**Port:** 9100

**Action:** Pass

**Rule 3: Allow windows_exporter metrics to nmon01**

**Protocol:** TCP

**Source:** 10.0.5.11 (nmon01)

**Destination:** windows_exporter

**Port:** 9182

**Action:** Pass

**Rule 4: Allow Promtail outbound to Loki on nmon01**

**Protocol:** TCP

**Source:** All (10.0.5.0/24)

**Destination:** 10.0.5.11 (Loki)

**Port:** 3100

**Action:** Pass

These rules allow all clients to send metrics and logs to the monitoring server.

# Part 5: Configure Grafana Data Sources

Once all hosts are running, connect Grafana to Prometheus and Loki.

## 5.1 Access Grafana

Open a web browser on any host with access to 10.0.5.1 and navigate to:

```
http://10.0.5.11:3000
```

Log in with the default credentials:

- Username: admin
 • Password: admin
You will be prompted to change the password on first login.

## 5.2 Add Prometheus Data Source

Click Connections in the left sidebar.

Select Add new connection.

Choose Prometheus.

Click the blue Add new data source button (top-right).

In Settings tab, under Connection, set Prometheus server URL to:

Scroll down and click Save & test.

You should see a green success message: "Data source is working."

## 5.3 Add Loki Data Source

Click Connections in the left sidebar.

Select Add new connection.

Choose Loki.

Click the blue Add new data source button (top-right).

In Settings tab, under Connection, set URL to:

Scroll down and click Save & test.

You should see the confirmation message.

## 5.4 Verify All Targets Are Up

In Grafana, go to Explore in the left sidebar.

Select the Prometheus data source (dropdown top).

In the query editor, type: up

Click Run query.

You should see metrics for all six targets:

- nmon01:9090 (Prometheus itself)
 • nmon01:9100, web01:9100 (Linux exporters)
 • ad01:9182, mgmt01:9182, wks01:9182 (Windows exporters)
All should display a value of 1 (up).

## 5.5 Verify Logs in Loki

In Grafana, go to Explore.

Select the Loki data source (dropdown top).

Click Label browser (right panel) and select computer label.

You should see options for: ad01, mgmt01, nmon01, web01, wks01.

Select one (e.g., {host="web01"}), then click Run query.

You should see log entries from that host.