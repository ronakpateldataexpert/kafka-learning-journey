# Step 04 — Start and Verify the Cluster

## Start Order

Always start in this order: ZooKeeper → Broker 1 → Broker 2.

**Tab 1 — ZooKeeper:**
```bash
zookeeper-server-start /mnt/d/confluent-7.8.2/etc/kafka/zookeeper.properties
```
Wait for:
```
binding to port 0.0.0.0/0.0.0.0:2181
```

**Tab 2 — Broker 1:**
```bash
kafka-server-start /mnt/d/confluent-7.8.2/etc/kafka/server-broker1.properties
```
Wait for:
```
[KafkaServer id=1] started
```

**Tab 3 — Broker 2:**
```bash
kafka-server-start /mnt/d/confluent-7.8.2/etc/kafka/server-broker2.properties
```
Wait for:
```
[KafkaServer id=2] started
```

---

## Verify Internal Topics
```bash
kafka-topics --list --bootstrap-server localhost:9092
```

Expected output:
```
__consumer_offsets
_confluent-command
_confluent-telemetry-metrics
_confluent_balancer_api_state
```

---

## Create and Describe a Test Topic
```bash
kafka-topics --create \
  --topic test-topic \
  --partitions 2 \
  --replication-factor 2 \
  --bootstrap-server localhost:9092
```
```bash
kafka-topics --describe --topic test-topic --bootstrap-server localhost:9092
```

Expected output:
```
Topic: test-topic   PartitionCount: 2   ReplicationFactor: 2
  Partition: 0   Leader: 2   Replicas: 2,1   Isr: 2,1
  Partition: 1   Leader: 1   Replicas: 1,2   Isr: 1,2
```

This confirms:
- Partitions are distributed across both brokers
- Leadership is balanced
- Both brokers are in ISR — fully replicated

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| Address already in use :2181 | Docker ZooKeeper running | docker compose down in PowerShell |
| Address already in use :8090 | Both brokers use same REST port | Add confluent.http.server.listeners=http://0.0.0.0:8091 to broker2 config |
| Address already in use :9092 | Previous broker not shut down | Kill the process or restart WSL |
