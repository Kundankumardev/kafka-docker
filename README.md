# Apache Kafka with ZooKeeper and Kafka UI - Docker Setup

[![Docker](https://img.shields.io/badge/Docker-Required-blue.svg)](https://www.docker.com/)
[![Kafka](https://img.shields.io/badge/Kafka-Latest-orange.svg)](https://kafka.apache.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](https://opensource.org/licenses/Apache-2.0)

Production-grade Docker Compose setup for Apache Kafka with ZooKeeper coordination and Kafka UI management interface. All services are configured to start automatically on system boot.

---

## 📋 Table of Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Validation](#validation)
- [Kafka UI](#kafka-ui)
- [Troubleshooting](#troubleshooting)
- [Security Notice](#security-notice)

---

## 🏗️ Architecture

This setup deploys a complete Kafka ecosystem with the following components:

| Component | Image | Port(s) | Purpose |
|-----------|-------|---------|---------|
| **ZooKeeper** | `bitnami/zookeeper:latest` | 2181 | Cluster coordination and metadata management |
| **Kafka Broker** | `bitnami/kafka:latest` | 9092 (internal)<br>9093 (external) | Message broker |
| **Kafka UI** | `provectuslabs/kafka-ui:latest` | 8080 | Web-based management interface |

### Network Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Docker Network                      │
│                  (kafka-network)                     │
│                                                      │
│  ┌──────────────┐      ┌──────────────┐            │
│  │  ZooKeeper   │◄─────┤  Kafka       │            │
│  │  :2181       │      │  :9092/:9093 │            │
│  └──────────────┘      └──────┬───────┘            │
│                               │                     │
│                        ┌──────▼───────┐            │
│                        │  Kafka UI    │            │
│                        │  :8080       │            │
│                        └──────────────┘            │
└─────────────────────────────────────────────────────┘
         │                      │
         │                      │
    Port 2181              Port 8080
    (ZooKeeper)            (Kafka UI)
         │                      │
         └──────────┬───────────┘
                    │
              Host Machine
```

### Auto-Start Mechanism

- **Docker Desktop**: Configured to start on Windows boot
- **Restart Policy**: All containers use `restart: always`
- **Health Checks**: Ensures services start in correct order
- **Dependencies**: `depends_on` with health conditions

---

## ✅ Prerequisites

### Required Software

1. **Docker Desktop for Windows**
   - Download from: https://www.docker.com/products/docker-desktop
   - Minimum version: 20.10.0+
   - Ensure WSL 2 backend is enabled (recommended)

2. **Docker Compose**
   - Included with Docker Desktop
   - Minimum version: 2.0.0+

### System Requirements

- **OS**: Windows 10/11 (64-bit)
- **RAM**: Minimum 8 GB (16 GB recommended)
- **Disk**: 10 GB free space
- **CPU**: 4 cores recommended

### Verify Installation

```powershell
# Check Docker version
docker --version
# Expected output: Docker version 24.x.x or higher

# Check Docker Compose version
docker compose version
# Expected output: Docker Compose version v2.x.x or higher

# Verify Docker is running
docker ps
# Should return empty list or running containers (no errors)
```

### Enable Docker Auto-Start

1. Open Docker Desktop
2. Go to **Settings** → **General**
3. Enable **Start Docker Desktop when you log in**
4. Click **Apply & Restart**

---

## 📁 Project Structure

```
kafka-docker/
│
├── docker-compose.yml          # Main orchestration file
├── README.md                   # This documentation
│
└── data/                       # Persistent data (auto-created)
    ├── zookeeper/              # ZooKeeper data and logs
    └── kafka/                  # Kafka broker data and logs
```

### Create Project Directory

```powershell
# Create project directory
mkdir kafka-docker
cd kafka-docker

# Create data directories
mkdir -p data\zookeeper
mkdir -p data\kafka
```

---

## 🚀 Installation

### Step 1: Clone or Create Project

```powershell
# Option A: Clone from repository
git clone <your-repo-url> kafka-docker
cd kafka-docker

# Option B: Create manually
mkdir kafka-docker
cd kafka-docker
# Then create docker-compose.yml (see Configuration section)
```

### Step 2: Create Docker Compose File

Create `docker-compose.yml` in the project root with the provided configuration (see [Configuration](#configuration) section).

### Step 3: Start the Stack

```powershell
# Start all services in detached mode
docker compose up -d

# Expected output:
# [+] Running 4/4
#  ✔ Network kafka-docker_kafka-network  Created
#  ✔ Container kafka-zookeeper           Started
#  ✔ Container kafka-broker              Started
#  ✔ Container kafka-ui                  Started
```

### Step 4: Verify Services

```powershell
# Check running containers
docker compose ps

# Expected output:
# NAME              IMAGE                            STATUS
# kafka-broker      bitnami/kafka:latest            Up (healthy)
# kafka-ui          provectuslabs/kafka-ui:latest   Up
# kafka-zookeeper   bitnami/zookeeper:latest        Up (healthy)
```

---

## ⚙️ Configuration

### ZooKeeper Configuration

| Environment Variable | Value | Description |
|---------------------|-------|-------------|
| `ALLOW_ANONYMOUS_LOGIN` | `yes` | Allows connections without authentication |
| `ZOO_PORT_NUMBER` | `2181` | Client connection port |
| `ZOO_TICK_TIME` | `2000` | Basic time unit in milliseconds |
| `ZOO_INIT_LIMIT` | `10` | Follower connection timeout (ticks) |
| `ZOO_SYNC_LIMIT` | `5` | Follower sync timeout (ticks) |

### Kafka Broker Configuration

| Environment Variable | Value | Description |
|---------------------|-------|-------------|
| `KAFKA_CFG_ZOOKEEPER_CONNECT` | `zookeeper:2181` | ZooKeeper connection string |
| `KAFKA_CFG_BROKER_ID` | `1` | Unique broker identifier |
| `KAFKA_CFG_LISTENERS` | `PLAINTEXT://:9092,EXTERNAL://:9093` | Listener configurations |
| `KAFKA_CFG_ADVERTISED_LISTENERS` | `PLAINTEXT://kafka:9092,EXTERNAL://localhost:9093` | Advertised addresses |
| `KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE` | `true` | Auto-create topics on first message |
| `KAFKA_CFG_LOG_RETENTION_HOURS` | `168` | Message retention (7 days) |
| `KAFKA_CFG_NUM_PARTITIONS` | `3` | Default partition count |
| `KAFKA_CFG_DEFAULT_REPLICATION_FACTOR` | `1` | Replication factor (single broker) |

### Kafka UI Configuration

| Environment Variable | Value | Description |
|---------------------|-------|-------------|
| `KAFKA_CLUSTERS_0_NAME` | `local-kafka` | Cluster display name |
| `KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS` | `kafka:9092` | Kafka broker address |
| `KAFKA_CLUSTERS_0_ZOOKEEPER` | `zookeeper:2181` | ZooKeeper address |
| `DYNAMIC_CONFIG_ENABLED` | `true` | Enable dynamic configuration |

### Listener Configuration Explained

Kafka uses two listeners for different connection scenarios:

- **PLAINTEXT (9092)**: Internal Docker network communication
  - Used by: Kafka UI, other containers
  - Address: `kafka:9092`

- **EXTERNAL (9093)**: Host machine connections
  - Used by: Applications running on Windows
  - Address: `localhost:9093`

---

## 🎯 Usage

### Start Services

```powershell
# Start all services
docker compose up -d

# Start specific service
docker compose up -d kafka

# Start with logs visible
docker compose up
```

### Stop Services

```powershell
# Stop all services (containers remain)
docker compose stop

# Stop and remove containers
docker compose down

# Stop and remove containers + volumes (deletes all data)
docker compose down -v
```

### View Logs

```powershell
# View all logs
docker compose logs

# Follow logs in real-time
docker compose logs -f

# View specific service logs
docker compose logs -f kafka

# View last 100 lines
docker compose logs --tail=100 kafka
```

### Restart Services

```powershell
# Restart all services
docker compose restart

# Restart specific service
docker compose restart kafka
```

### Access Container Shell

```powershell
# Access Kafka broker shell
docker exec -it kafka-broker bash

# Access ZooKeeper shell
docker exec -it kafka-zookeeper bash
```

---

## ✔️ Validation

### Create a Test Topic

```powershell
# Create topic with 3 partitions
docker exec -it kafka-broker kafka-topics.sh \
  --create \
  --bootstrap-server localhost:9092 \
  --topic test-topic \
  --partitions 3 \
  --replication-factor 1

# Expected output:
# Created topic test-topic.
```

### List Topics

```powershell
docker exec -it kafka-broker kafka-topics.sh \
  --list \
  --bootstrap-server localhost:9092

# Expected output:
# test-topic
```

### Describe Topic

```powershell
docker exec -it kafka-broker kafka-topics.sh \
  --describe \
  --topic test-topic \
  --bootstrap-server localhost:9092

# Expected output:
# Topic: test-topic   PartitionCount: 3   ReplicationFactor: 1
# Topic: test-topic   Partition: 0    Leader: 1   Replicas: 1   Isr: 1
# ...
```

### Produce Messages

```powershell
# Start console producer
docker exec -it kafka-broker kafka-console-producer.sh \
  --broker-list localhost:9092 \
  --topic test-topic

# Type messages (press Enter after each):
> Hello Kafka
> Message 2
> Test message 3
# Press Ctrl+C to exit
```

### Consume Messages

```powershell
# Start console consumer (from beginning)
docker exec -it kafka-broker kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic test-topic \
  --from-beginning

# Expected output:
# Hello Kafka
# Message 2
# Test message 3
# Press Ctrl+C to exit
```

### Verify from Host Machine

```powershell
# Using kafkacat (if installed)
kafkacat -b localhost:9093 -L

# Using Python (kafka-python library)
# See example in validation scripts
```

---

## 🖥️ Kafka UI

### Access Kafka UI

1. **Open Browser**: Navigate to http://localhost:8080
2. **Select Cluster**: Click on `local-kafka`
3. **Explore Features**:
   - Topics
   - Brokers
   - Consumers
   - Schema Registry (if configured)

### Features

#### Topic Management

- **View Topics**: Browse all topics with partition and replica info
- **Create Topics**: Web-based topic creation with custom settings
- **Delete Topics**: Remove topics (if enabled in Kafka config)
- **Topic Configuration**: View and modify topic-level settings

#### Message Inspection

- **Browse Messages**: View messages in topics
- **Search**: Filter messages by key, value, or headers
- **Produce Messages**: Send test messages via UI
- **Message Format**: JSON, Avro, Protobuf support

#### Monitoring

- **Broker Health**: Monitor broker status and metrics
- **Consumer Groups**: Track consumer lag and offsets
- **Partition Distribution**: Visualize partition leadership

### Screenshots

Access the UI at http://localhost:8080 to see:

- **Dashboard**: Cluster overview with broker count, topic count
- **Topics Page**: List of all topics with size and message count
- **Messages View**: Browse and search messages with filtering
- **Consumers**: Active consumer groups and their lag

---

## 🔧 Troubleshooting

### Kafka Not Reachable from Host

**Symptom**: Cannot connect to Kafka from Windows applications

**Solution**:
```powershell
# Verify advertised listeners
docker exec -it kafka-broker bash -c "cat /opt/bitnami/kafka/config/server.properties | grep advertised"

# Should show:
# advertised.listeners=PLAINTEXT://kafka:9092,EXTERNAL://localhost:9093

# Use port 9093 from host applications
# Example connection string: localhost:9093
```

### Port Conflicts

**Symptom**: Error: "port is already allocated"

**Solution**:
```powershell
# Check what's using the port (example: 9092)
netstat -ano | findstr :9092

# Kill the process or change port in docker-compose.yml
# Example: Change "9092:9092" to "9094:9092"
```

### Containers Restarting Continuously

**Symptom**: Container status shows "Restarting"

**Solution**:
```powershell
# Check logs for errors
docker compose logs kafka

# Common causes:
# 1. Insufficient memory - increase Docker Desktop memory limit
# 2. ZooKeeper not ready - wait for health check
# 3. Port conflicts - check netstat

# Verify health status
docker inspect kafka-broker | findstr Health
```

### Volume Permission Issues

**Symptom**: Permission denied errors in logs

**Solution**:
```powershell
# On Windows, ensure Docker Desktop has access to the drive
# Settings → Resources → File Sharing → Add drive

# Recreate volumes
docker compose down -v
docker compose up -d
```

### ZooKeeper Connection Timeout

**Symptom**: Kafka logs show "Connection to ZooKeeper timed out"

**Solution**:
```powershell
# Verify ZooKeeper is healthy
docker compose ps zookeeper

# Check ZooKeeper logs
docker compose logs zookeeper

# Restart in order
docker compose restart zookeeper
# Wait 10 seconds
docker compose restart kafka
```

### Kafka UI Not Loading

**Symptom**: Cannot access http://localhost:8080

**Solution**:
```powershell
# Check if container is running
docker compose ps kafka-ui

# Check logs
docker compose logs kafka-ui

# Verify Kafka is accessible
docker exec -it kafka-ui nc -zv kafka 9092

# Restart Kafka UI
docker compose restart kafka-ui
```

### Data Persistence Issues

**Symptom**: Data lost after restart

**Solution**:
```powershell
# Verify volumes are mounted
docker compose config | findstr volumes

# Check volume contents
docker exec -it kafka-broker ls -la /bitnami/kafka

# Ensure you're not using 'docker compose down -v'
# Use 'docker compose down' to preserve volumes
```

---

## 🔒 Security Notice

> [!CAUTION]
> **This setup is intended for development and testing purposes only.**

### Current Configuration

- ✅ No authentication (ALLOW_ANONYMOUS_LOGIN=yes)
- ✅ No encryption (PLAINTEXT listeners)
- ✅ No authorization (ACLs disabled)
- ✅ No SSL/TLS
- ✅ No SASL authentication

### Production Hardening Checklist

For production deployments, implement the following:

- [ ] **Enable SASL Authentication**
  - SASL/PLAIN, SASL/SCRAM, or SASL/GSSAPI
  - Configure user credentials

- [ ] **Enable SSL/TLS Encryption**
  - Generate SSL certificates
  - Configure SSL listeners
  - Update client configurations

- [ ] **Implement Authorization**
  - Enable Kafka ACLs
  - Define topic and consumer group permissions
  - Use principle of least privilege

- [ ] **Network Security**
  - Use private networks
  - Implement firewall rules
  - Restrict port access

- [ ] **Monitoring and Logging**
  - Enable audit logging
  - Set up monitoring (Prometheus/Grafana)
  - Configure alerts

- [ ] **Resource Limits**
  - Set memory and CPU limits
  - Configure disk quotas
  - Implement rate limiting

### Recommended Reading

- [Kafka Security Documentation](https://kafka.apache.org/documentation/#security)
- [Bitnami Kafka Security Guide](https://github.com/bitnami/bitnami-docker-kafka#security)
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)

---

## 📚 Additional Resources

### Official Documentation

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Kafka UI GitHub](https://github.com/provectus/kafka-ui)
- [Bitnami Kafka Docker Hub](https://hub.docker.com/r/bitnami/kafka)
- [Bitnami ZooKeeper Docker Hub](https://hub.docker.com/r/bitnami/zookeeper)

### Useful Commands Reference

```powershell
# View Docker Compose configuration
docker compose config

# Check resource usage
docker stats

# Clean up unused resources
docker system prune -a

# Export logs to file
docker compose logs > kafka-logs.txt

# Backup volumes
docker run --rm -v kafka-docker_kafka-data:/data -v ${PWD}:/backup alpine tar czf /backup/kafka-backup.tar.gz /data
```

### Environment Variables Reference

Full list of configuration options:
- [Kafka Configuration](https://kafka.apache.org/documentation/#configuration)
- [Bitnami Kafka Environment Variables](https://github.com/bitnami/bitnami-docker-kafka#environment-variables)

---

## 📝 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📧 Support

For issues and questions:
- Open an issue on GitHub
- Check existing issues and discussions
- Review troubleshooting section above

---

**Happy Streaming! 🚀**
