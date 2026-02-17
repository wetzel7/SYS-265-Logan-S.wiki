# ELK Stack on Ubuntu Docker VM - Complete Setup Guide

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

### Step 3: Create Docker Compose File
Create a `docker-compose.yml` file:
```bash
sudo vi docker-compose.yml
```

Add the following configuration:
```yaml
services:
  elasticsearch:
    image: elasticsearch:8.11.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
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
      - LS_JAVA_OPTS=-Xmx256m -Xms256m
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

### Step 4: Create Logstash Configuration
```bash
# Create directories from the elk-stack directory
mkdir -p logstash/pipeline
mkdir -p logstash/config

# Create Logstash configuration file
sudo vi logstash/config/logstash.yml
```

Add:
```yaml
http.host: "0.0.0.0"
xpack.monitoring.elasticsearch.hosts: ["http://elasticsearch:9200"]
```

Create a basic pipeline configuration:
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

### Step 5: Start the ELK Stack
```bash
sudo docker-compose up -d
```

**Note:** This will take tons of time the first time

### Step 6: Verify the Installation
```bash
# Check if containers are running
docker-compose ps

# Check Elasticsearch
curl http://localhost:9200

# Check Kibana
curl http://localhost:5601
```

### Step 7: Access Kibana
Open your web browser and navigate to:
```
http://localhost:5601
```

Or if accessing remotely:
```
http://YOUR_SERVER_IP:5601
```

## Useful Commands

**View logs:**
```bash
docker-compose logs -f
```

**View specific service logs:**
```bash
docker-compose logs -f elasticsearch
docker-compose logs -f logstash
docker-compose logs -f kibana
```

**Stop the stack:**
```bash
docker-compose down
```

**Stop and remove volumes:**
```bash
docker-compose down -v
```

**Restart services:**
```bash
docker-compose restart
```

**Check running containers:**
```bash
docker ps
```


## File Structure
After setup, your directory should look like:
```
elk-stack/
├── docker-compose.yml
└── logstash/
    ├── config/
    │   └── logstash.yml
    └── pipeline/
        └── logstash.conf
```

## Part 2: ELK Stack Setup and Configuration

### Step 1: Access Kibana Interface
1. Open your browser and go to `http://localhost:5601` (or server IP)
2. Wait for Kibana to fully load 

### Step 2: Create First Index Pattern

1. In Kibana click the menu in the top left
2. Scroll down to Management → Stack Management
3. Click **Index Management** to verify Elasticsearch is working (check hidden indices)
4. Go back to Home
5. Click **"Try sample data"** 
6. Add one or more sample datasets 
7. Click **"View data"** to explore the sample dashboards

### Step 3: Explore Your Data in Discover

1. Click the menu → **Analytics** → **Discover**
2. Select your data view from the dropdown (top left)
3. You should see your data or sample data displayed

### Step 4: Create Your First Visualization

1. Click the menu → **Analytics** → **Visualize Library**
2. Click **"Create visualization"**
3. Choose a visualization type:
   - **Lens** (recommended for beginners - drag and drop interface)
   - **TSVB** (Time Series Visual Builder)
   - **Vega** (advanced custom visualizations)
4. Select your data source
5. Drag fields to create your visualization
6. Click **"Save"** and give it a name

### Step 5: Create a Dashboard

1. Click the menu → **Analytics** → **Dashboard**
2. Click **"Create dashboard"**
3. Click **"Add from library"** to add existing visualizations
   - Or click **"Create visualization"** to create new ones
4. Arrange your visualizations by dragging them
5. Resize panels by dragging the corners
6. Click **"Save"** and name your dashboard

### Step 6: Setting Up Alerts 

1. Click the menu → **Management** → **Stack Management**
2. Under **Alerts and Insights**, click **Rules**
3. Click **"Create rule"**
> If you are met with Additional setup required:
>
> 1. Generate three keys using openssl rand -hex 32 three times
>
> 2. Update the docker compose file kibana section under environment to look like:
> ```
>     environment:
>      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
>      - XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY=your_first_32_char_key_here
>      - XPACK_REPORTING_ENCRYPTIONKEY=your_second_32_char_key_here
>      - XPACK_SECURITY_ENCRYPTIONKEY=your_third_32_char_key_here
> ```
> 
> 3. Restart kibana using sudo docker-compose restart kibana
4. Choose a rule type (e.g., "Elasticsearch query")
5. Configure your alert conditions
6. Set up actions (email, Slack, webhook, etc.)
7. Click **"Save"**

### Step 7: Configure Index Lifecycle Management (Optional)

1. Click the menu → **Management** → **Stack Management**
2. Click **Index Lifecycle Policies** under **Data**
3. Click **"Create policy"**
4. Define phases:
   - **Hot**: Active indexing and querying
   - **Warm**: Less frequent queries
   - **Cold**: Infrequent access
   - **Delete**: Remove old data
5. Example policy:
```
   Hot phase: 7 days
   Warm phase: 30 days
   Delete phase: 90 days
```
6. Apply the policy to your indices

### Step 8: Send Test Data to Logstash

Create a simple test script to send data:
```bash
# Install netcat if not already installed
sudo apt install netcat -y

# Send a test message
echo '{"message": "Test log entry", "level": "INFO"}' | nc localhost 5044
```

Or use Filebeat to ship logs (see next section).

---

## Part 3: Installing and Configuring Filebeat (Log Shipper)

### Step 1: Install Filebeat
```bash
# Download and install Filebeat
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.11.0-amd64.deb
sudo dpkg -i filebeat-8.11.0-amd64.deb
```

### Step 2: Configure Filebeat
```bash
# Backup the original config
sudo cp /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.bak

# Edit the configuration
sudo vi /etc/filebeat/filebeat.yml
```

Key configurations to set:
```yaml
# Configure which logs to collect
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/syslog
    - /var/log/auth.log
    # Add more log paths as needed

# Output to Logstash
output.logstash:
  hosts: ["localhost:5044"]

# Comment out Elasticsearch output if present
#output.elasticsearch:
#  hosts: ["localhost:9200"]
```

### Step 3: Enable and Start Filebeat
```bash
# Enable Filebeat modules (optional - for specific services)
sudo filebeat modules enable system
sudo filebeat modules list

# Test the configuration
sudo filebeat test config
sudo filebeat test output

# Start Filebeat
sudo systemctl enable filebeat
sudo systemctl start filebeat

# Check status
sudo systemctl status filebeat
```

### Step 4: Verify Data is Flowing
```bash
# Check Filebeat logs
sudo journalctl -u filebeat -f

# Check Logstash is receiving data
docker-compose logs -f logstash

# In Kibana, go to Discover and you should see filebeat-* indices
```

