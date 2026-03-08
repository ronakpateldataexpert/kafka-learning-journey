# Step 03 — Cluster Configuration

## Goal
Configure ZooKeeper and 2 Kafka brokers for a local 2-broker cluster.

---

## ZooKeeper Configuration

File: `/mnt/d/confluent-7.8.2/etc/kafka/zookeeper.properties`

Key changes from default:
```properties
dataDir=/mnt/d/kafka-data/zookeeper
clientPort=2181
```

---

## Broker 1 Configuration

File: `/mnt/d/confluent-7.8.2/etc/kafka/server-broker1.properties`
```properties
broker.id=1
listeners=PLAINTEXT://localhost:9092
log.dirs=/mnt/d/kafka-data/broker1
zookeeper.connect=localhost:2181
```

---

## Broker 2 Configuration

File: `/mnt/d/confluent-7.8.2/etc/kafka/server-broker2.properties`
```properties
broker.id=2
listeners=PLAINTEXT://localhost:9093
log.dirs=/mnt/d/kafka-data/broker2
zookeeper.connect=localhost:2181
confluent.http.server.listeners=http://0.0.0.0:8091
```

> **Note on port 8091:** Confluent Platform embeds a REST server in each broker.
> Both brokers default to port 8090. Broker 2 must be set to 8091 explicitly
> to avoid a BindException on startup.

---

## Architecture Summary
```
ZooKeeper   localhost:2181
Broker 1    localhost:9092    REST: localhost:8090
Broker 2    localhost:9093    REST: localhost:8091
```

---

## VS Code Terminal Tab Convention

| Tab | Role | Command |
|-----|------|---------|
| Tab 1 (Ubuntu) | ZooKeeper | zookeeper-server-start ... |
| Tab 2 (Ubuntu) | Broker 1 | kafka-server-start ...broker1.properties |
| Tab 3 (Ubuntu) | Broker 2 | kafka-server-start ...broker2.properties |
| Tab 4 (Ubuntu) | Admin / verify | kafka-topics, kafka-console-* |
| PowerShell | Windows / Docker | docker compose, git |
