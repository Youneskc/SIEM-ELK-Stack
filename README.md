#  SIEM with ELK Stack

Security Information and Event Management system using Elasticsearch, Logstash, Kibana, and Filebeat for real-time threat detection and monitoring.

##  About

This project implements a complete SIEM solution using the ELK Stack to:
- Collect logs from multiple sources
- Detect security threats in real-time
- Visualize attacks on interactive dashboards
- Monitor network traffic and system events

##  Technologies

- **Elasticsearch** - Search and analytics engine
- **Logstash** - Log processing pipeline
- **Kibana** - Data visualization dashboard
- **Filebeat** - Lightweight log shipper
- **Docker** - Containerization platform

##  Features

- **Real-time Detection**: SSH brute force, port scans, web attacks
- **Geolocation**: Track attack origins on world map
- **Dashboards**: Pre-built visualizations for security events
- **Alerting**: Automatic alerts for suspicious activities

##  Project Structure

SIEM-ELK-Project/
├── docker-compose.yml       # Docker orchestration
├── config/
│   ├── logstash.conf       # Logstash pipeline
│   └── filebeat.yml        # Filebeat configuration
├── logs/                   # Log files (generated)
├── scripts/                # Log generation scripts
├── dashboards/             # Kibana dashboard exports
└── docs/                   # Documentation


##  Installation

### Prerequisites

- Docker Desktop installed
- 50 GB disk space

### Steps

1. **Clone the repository**
git clone https://github.com/Youneskc/SIEM-ELK-Stack.git
cd SIEM-ELK-Stack

2. **Start ELK Stack**
```
docker-compose up -d
```

3. **Wait for services to start** 

4. **Access Kibana**
```
http://localhost:5601
```

5. **Create index pattern**
- Go to Management → Index Patterns
- Create pattern: `siem-logs-*`
- Select `@timestamp` as time field

##  Usage

### Generate test logs

Create sample logs in `logs/` folder or use the provided scripts:
```
python scripts/generate_logs.py
```

### View dashboards

1. Open Kibana: `http://localhost:5601`
2. Go to Dashboard section
3. Explore security events

### Stop the system
```
docker-compose down
```

##  Detection Rules

The system detects:
- **SSH Brute Force**: Multiple failed login attempts
- **Port Scanning**: Sequential port access patterns
- **SQL Injection**: Malicious database queries
- **XSS Attacks**: Cross-site scripting attempts
- **Directory Traversal**: Unauthorized file access

##  Results

Real-time security monitoring with:
- Attack visualization by country
- Top malicious IPs
- Event timeline
- Severity classification

See `results/` folder for screenshots.

##  Author :

Youneskc


