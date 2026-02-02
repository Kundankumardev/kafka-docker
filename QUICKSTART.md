# Kafka Docker Setup - Quick Start Guide

## ✅ Setup Complete!

Your Kafka environment is now running with the following services:

- **ZooKeeper**: Running on port 2181
- **Kafka Broker**: Running on ports 9092 (internal) and 9093 (external)
- **Kafka UI**: Running on port 8080

## 🚀 Access Services

### Kafka UI (Web Interface)
Open your browser and navigate to:
```
http://localhost:8080
```

### Verify Installation

Test topic has been created successfully:
```powershell
docker exec -it kafka-broker kafka-topics --list --bootstrap-server localhost:9092
```

## 📝 Common Commands

### View Running Containers
```powershell
docker compose ps
```

### View Logs
```powershell
# All services
docker compose logs -f

# Specific service
docker compose logs -f kafka
docker compose logs -f zookeeper
docker compose logs -f kafka-ui
```

### Stop Services
```powershell
docker compose stop
```

### Start Services
```powershell
docker compose start
```

### Restart Services
```powershell
docker compose restart
```

### Stop and Remove (keeps data)
```powershell
docker compose down
```

### Stop and Remove Everything (deletes data)
```powershell
docker compose down -v
```

## 🧪 Test Kafka

### Create a Topic
```powershell
docker exec -it kafka-broker kafka-topics --create --bootstrap-server localhost:9092 --topic my-topic --partitions 3 --replication-factor 1
```

### List Topics
```powershell
docker exec -it kafka-broker kafka-topics --list --bootstrap-server localhost:9092
```

### Produce Messages
```powershell
docker exec -it kafka-broker kafka-console-producer --broker-list localhost:9092 --topic my-topic
# Type messages and press Enter
# Press Ctrl+C to exit
```

### Consume Messages
```powershell
docker exec -it kafka-broker kafka-console-consumer --bootstrap-server localhost:9092 --topic my-topic --from-beginning
# Press Ctrl+C to exit
```

## 🔄 Auto-Start Configuration

All services are configured with `restart: always`, which means:
- ✅ Containers restart automatically if they crash
- ✅ Containers start automatically when Docker Desktop starts
- ✅ Containers start automatically after system reboot

To ensure auto-start on Windows boot:
1. Open Docker Desktop
2. Go to Settings → General
3. Enable "Start Docker Desktop when you log in"

## 📊 What's Different from Bitnami Images

This setup uses **Confluent Platform** images instead of Bitnami:
- `confluentinc/cp-zookeeper:7.6.0` (instead of bitnami/zookeeper)
- `confluentinc/cp-kafka:7.6.0` (instead of bitnami/kafka)

**Why?**
- More reliable and widely used in production
- Better Docker Hub availability
- Official Confluent support
- Industry standard for Kafka deployments

## 🛠️ Troubleshooting

### Containers Not Starting
```powershell
# Check logs
docker compose logs

# Restart services
docker compose restart
```

### Port Already in Use
```powershell
# Check what's using the port
netstat -ano | findstr :9092

# Kill the process or change port in docker-compose.yml
```

### Cannot Access Kafka UI
```powershell
# Verify all services are healthy
docker compose ps

# Should show "Up (healthy)" for all services
```

### Reset Everything
```powershell
# Stop and remove all containers and volumes
docker compose down -v

# Remove data directories
Remove-Item -Recurse -Force data\*

# Recreate directories
mkdir data\zookeeper, data\kafka

# Start fresh
docker compose up -d
```

## 📚 Next Steps

1. **Explore Kafka UI**: Visit http://localhost:8080 to browse topics and messages
2. **Read Full Documentation**: See [README.md](README.md) for comprehensive guide
3. **Create Your Topics**: Start building your Kafka applications
4. **Monitor Performance**: Use Kafka UI to track consumer lag and broker health

## 🎯 Connection Strings for Your Applications

### From Docker Containers (same network)
```
kafka:9092
```

### From Windows Host Machine
```
localhost:9093
```

### ZooKeeper Connection
```
localhost:2181
```

---

**Happy Streaming! 🚀**

For detailed documentation, see [README.md](README.md)
