# ELK Stack Complete Setup & Configuration Guide
## Ubuntu Docker VM with Filebeat Log Shipping

---



## Part 1: ELK Stack Installation

### Step 1: Configure System Settings

ELK stack requires increasing the virtual memory map count:

```bash
# Temporarily increase vm.max_map_count
sudo sysctl -w vm.max_map_count=262144

# Make it permanent
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

### Step 2: Create Project Directory

```bash
mkdir elk-stack
cd elk-stack
```

### Step 3: Create Docker Compose File (READ 3 and 4 Prior to completing)

```bash
sudo vi docker-compose.yml
```

Press `i` to enter INSERT mode, paste the content below, press `Esc`, then type `:wq` and press `Enter` to save:

```yaml
services:
  elasticsearch:
    image: elasticsearch:8.11.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms256m -Xmx256m
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    networks:
      - elk

  logstash:
    image: logstash:8.11.0
    container_name: logstash
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml
    ports:
      - "5044:5044"
      - "9600:9600"
    environment:
      - LS_JAVA_OPTS=-Xmx128m -Xms128m
    networks:
      - elk
    depends_on:
      - elasticsearch

  kibana:
    image: kibana:8.11.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY=your_first_32_char_key_here
      - XPACK_REPORTING_ENCRYPTIONKEY=your_second_32_char_key_here
      - XPACK_SECURITY_ENCRYPTIONKEY=your_third_32_char_key_here
    networks:
      - elk
    depends_on:
      - elasticsearch

networks:
  elk:
    driver: bridge

volumes:
  elasticsearch_data:
```

> **Note:** Replace the three `your_*_key_here` values with generated encryption keys (see Step 4 below).

### Step 4: Generate Kibana Encryption Keys

Run this three times to generate three unique keys:

```bash
openssl rand -hex 32
openssl rand -hex 32
openssl rand -hex 32
```

Copy each output into the corresponding environment variable in `docker-compose.yml`.

### Step 5: Create Logstash Configuration

```bash
# Create directories from inside the elk-stack directory
mkdir -p logstash/pipeline
mkdir -p logstash/config

# Create Logstash config file
sudo vi logstash/config/logstash.yml
```

Add:

```yaml
http.host: "0.0.0.0"
xpack.monitoring.elasticsearch.hosts: ["http://elasticsearch:9200"]
```

Create the pipeline configuration:

```bash
sudo vi logstash/pipeline/logstash.conf
```

Add:

```
input {
  beats {
    port => 5044
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "logstash-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

### Step 6: Start the ELK Stack

```bash
sudo docker-compose up -d
```

> **Note:** The first run will take 5-15 minutes cause Docker downloads 2GB of images

### Step 7: Verify the Stack is Running

```bash
# Check all containers are up
docker-compose ps

# Check Elasticsearch (wait ~1 minute after starting)
curl http://localhost:9200

# Check cluster health
curl http://localhost:9200/_cluster/health?pretty
```

### Step 8: Access Kibana

Open your browser and go to:

```
http://YOUR_SERVER_IP:5601
```

> If prompted for an enrollment token: Click Configure manually instead. 

---

## Part 2: Kibana Setup & Configuration

### Step 1: Verify Elasticsearch in Index Management

1. Click the menu → **Management** → **Stack Management**
2. Click **Index Management**
3. You should see system indices (`.kibana*`, `.apm*`, etc.) all showing **green** health status
4. Yellow status is normal on single-node setups 

### Step 2: Create a Data View for Logstash Data

Once Filebeat is shipping logs (see Part 3), data lands in `logstash-*` indices:

1. Go to **Management** → **Stack Management** → **Data Views**
2. Click **"Create data view"**
3. Configure:
   - **Name:** `Logstash`
   - **Index pattern:** `logstash-*`
   - **Timestamp field:** `@timestamp`
4. Click **"Save data view to Kibana"**

### Step 3: Explore Data in Discover

1. Click  menu → **Analytics** → **Discover**
2. Select `logstash-*` from the data view dropdown
3. Set the time range to **Last 1 hour** (top right)
4. You should see log entries flowing in

---

## Part 3: Installing & Configuring Filebeat

Filebeat must be installed on **every machine you want to monitor** and points back to your ELK stack.

### Step 1: Install Filebeat via APT

```bash
# Add Elastic GPG key
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -

# Add Elastic repository
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list

# Update and install
sudo apt update
sudo apt install filebeat -y
```

### Step 2: Configure Filebeat

```bash
sudo vi /etc/filebeat/filebeat.yml
```

Replace the entire contents with:

```yaml
filebeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: false

filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/syslog
    - /var/log/auth.log
    - /var/log/*.log
  fields:
    source_type: ubuntu_system
    host_ip: YOUR_SERVER_IP

output.logstash:
  hosts: ["YOUR_ELK_SERVER_IP:5044"]
```

> Make sure `output.logstash.hosts` points to port **5044** (Logstash), NOT port 5601 (Kibana).

### Step 3: Load Ingest Pipelines into Elasticsearch

Since Filebeat outputs to Logstash and not directly to Elasticsearch, pipelines must be loaded separately:

```bash
# Load ingest pipelines
sudo filebeat setup --pipelines --modules system \
  -E 'output.logstash.enabled=false' \
  -E 'output.elasticsearch.enabled=true' \
  -E 'output.elasticsearch.hosts=["YOUR_ELK_SERVER_IP:9200"]'

# Load index templates
sudo filebeat setup --index-management \
  -E 'output.logstash.enabled=false' \
  -E 'output.elasticsearch.enabled=true' \
  -E 'output.elasticsearch.hosts=["YOUR_ELK_SERVER_IP:9200"]'

# Load dashboards
sudo filebeat setup --dashboards \
  -E 'output.logstash.enabled=false' \
  -E 'output.elasticsearch.enabled=true' \
  -E 'output.elasticsearch.hosts=["YOUR_ELK_SERVER_IP:9200"]'
```

### Step 4: Fix File Permissions and Access

```bash
# Fix log file permissions
sudo chmod 644 /var/log/syslog
sudo chmod 644 /var/log/auth.log

# Add filebeat to adm group for log access
sudo usermod -aG adm filebeat

# Clear the Filebeat registry to force re-reading of all files
sudo systemctl stop filebeat
sudo rm -rf /var/lib/filebeat/*
```

### Step 5: Enable System Module

```bash
sudo filebeat modules enable system

# Verify it's enabled
sudo filebeat modules list
```

### Step 6: Test Configuration

```bash
sudo filebeat test config
sudo filebeat test output
```

Expected output for `test output`:
```
logstash: YOUR_ELK_SERVER_IP:5044...
  connection... OK
  talk to server... OK
```

The `TLS WARN: secure connection disabled` warning is normal for development.

### Step 7: Start Filebeat

```bash
sudo systemctl enable filebeat
sudo systemctl start filebeat

# Verify it's running
sudo systemctl status filebeat

# Watch logs for confirmation
sudo journalctl -u filebeat -f | grep -E "harvester|published|events|error"
```

Look for these good signs in the logs:
```
"harvester":{"open_files":X,"running":X}  ← Reading files
"events":{"active":X}                     ← Events queued
"published":X                             ← Events sent
"Connection established"                  ← Connected to Logstash
```

### Step 8: Verify Data in Elasticsearch

```bash
# Check indices exist
curl http://YOUR_ELK_SERVER_IP:9200/_cat/indices?v

# Should show logstash-YYYY.MM.DD with document count > 0
```

---

## Part 4: Setting Up Alerts in Kibana

### Step 1: Configure Encryption Keys (Required for Alerting)

If you see "Additional setup required - You must configure an encryption key to use Alerting", ensure your `docker-compose.yml` has the three encryption keys set (see Part 1, Step 3 and 4), then restart Kibana:

```bash
cd ~/elk-stack
sudo docker-compose restart kibana
```

### Step 2: Create a Failed Login Alert

1. Go to **Management** → **Stack Management** → **Rules**
2. Click **"Create rule"**
3. Select **Elasticsearch query** → **Metric threshold** or **Elasticsearch query**
4. Configure conditions:
   - **When:** Document count
   - **IS ABOVE:** 5 → Alert (red)
   - **IS ABOVE:** 2 → Warning (yellow)
   - **FOR THE LAST:** 5 minutes
5. Add query:

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "event.action": "ssh_login"
          }
        },
        {
          "match": {
            "event.outcome": "failure"
          }
        }
      ]
    }
  }
}
```

6. Add Action → Select **Index**:
   - **Index:** `alert-failed-logins`
   - **Document to index:**

```json
{
  "rule_name": "{{rule.name}}",
  "alert_time": "{{date}}",
  "failed_login_count": "{{context.hits}}",
  "threshold_exceeded": true,
  "message": "Detected {{context.hits}} failed login attempts in the last 5 minutes"
}
```

7. Click **Save**

### Step 3: Test the Alert

```bash
# Generate failed SSH login attempts (run 6+ times)
ssh wronguser@localhost

# After triggering, check for alert documents
curl http://YOUR_ELK_SERVER_IP:9200/alert-failed-logins/_search?pretty
```

> **Note:** The `index_not_found_exception` error on this index is normal until the alert fires for the first time.

---


## Useful Commands

```bash
# View all container logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f elasticsearch
docker-compose logs -f logstash
docker-compose logs -f kibana

# Stop the stack
docker-compose down

# Stop and remove all data volumes
docker-compose down -v

# Restart all services
docker-compose restart

# Check running containers
docker ps

# Check memory usage
free -h
docker stats --no-stream

# Check Elasticsearch health
curl http://YOUR_ELK_SERVER_IP:9200/_cluster/health?pretty

# List all indices
curl http://YOUR_ELK_SERVER_IP:9200/_cat/indices?v

# Check Filebeat status
sudo systemctl status filebeat
sudo journalctl -u filebeat -f
```

---

## Troubleshooting

### Elasticsearch fails to start
```bash
# Check memory
free -h
# Verify vm.max_map_count
sysctl vm.max_map_count
# Check disk space
df -h
# View logs
docker-compose logs elasticsearch
```

### Kibana keeps crashing
Most likely a memory issue. Either:
- Stop other containers to free RAM: `docker stop <container_name>`
- Increase VM RAM to 4GB+ in Proxmox
- Reduce memory limits in `docker-compose.yml`:
```yaml
kibana:
  mem_limit: 400m
  environment:
    - NODE_OPTIONS=--max-old-space-size=256
```

### Filebeat not sending data
```bash
# Check Filebeat is running
sudo systemctl status filebeat

# Check for errors
sudo journalctl -u filebeat -n 30 --no-pager

# Verify correct port (must be 5044, NOT 5601)
grep "hosts:" /etc/filebeat/filebeat.yml

# Test connection to Logstash
nc -zv YOUR_ELK_SERVER_IP 5044

# Reset registry if harvester shows 0 files
sudo systemctl stop filebeat
sudo rm -rf /var/lib/filebeat/*
sudo systemctl start filebeat
```

### No data in Kibana
```bash
# Check which indices have data
curl http://YOUR_ELK_SERVER_IP:9200/_cat/indices?v

# Data goes to logstash-* NOT filebeat-*
# Make sure your Data View uses: logstash-*
```
### Permission denied on log files
```bash
sudo chmod 644 /var/log/syslog
sudo chmod 644 /var/log/auth.log
sudo usermod -aG adm filebeat
sudo systemctl restart filebeat
```

---

## File Structure

After full setup, your directory should look like:

```
elk-stack/
├── docker-compose.yml
└── logstash/
    ├── config/
    │   └── logstash.yml
    └── pipeline/
        └── logstash.conf
```

---

## Architecture Overview

```
Filebeat (each host)
    │
    ▼
Logstash :5044  ←── Receives and processes logs
    │
    ▼
Elasticsearch :9200  ←── Stores data in logstash-* indices
    │
    ▼
Kibana :5601  ←── Visualize, search, and alert
```

### Key Ports
| Service       | Port | Purpose                    |
|---------------|------|----------------------------|
| Elasticsearch | 9200 | REST API / data queries    |
| Elasticsearch | 9300 | Node communication         |
| Logstash      | 5044 | Beats input (Filebeat)     |
| Logstash      | 9600 | Logstash monitoring API    |
| Kibana        | 5601 | Web UI                     |