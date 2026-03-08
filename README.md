# Kafka Learning Journey

A hands-on documentation of my Apache Kafka / Confluent Platform learning path,
built toward **CCAAK** (Confluent Certified Administrator for Apache Kafka)
and **CCDAK** (Confluent Certified Developer for Apache Kafka) certifications.

---

## Environment

| Item | Detail |
|------|--------|
| Host OS | Windows 11 (Intel i7, 16GB RAM) |
| Kafka Runtime | WSL2 Ubuntu on Windows |
| Confluent Platform | 7.8.2 (tar.gz install — no Docker) |
| Java | OpenJDK 17 |
| Storage | D drive (100GB free) |

> **Why no Docker?** Real tar.gz install simulates production RHEL 9 environments
> closely — config files, process management, and troubleshooting are all hands-on.

---

## Cluster Architecture
```
ZooKeeper        :2181
Broker 1         :9092   REST :8090
Broker 2         :9093   REST :8091
```

- 2-broker setup balances learning depth with laptop resource constraints
- Replication factor 2 — every topic can be fully replicated
- All data stored under `D:\kafka-data\`

---

## Repo Structure
```
kafka-learning-journey/
├── README.md
├── setup/
│   ├── 01-wsl2-setup.md
│   ├── 02-confluent-install.md
│   ├── 03-cluster-config.md
│   └── 04-verify-cluster.md
└── configs/
    ├── zookeeper.properties
    ├── server-broker1.properties
    └── server-broker2.properties
```

---

## Quick Start

**Tab 1 — ZooKeeper:**
```bash
zookeeper-server-start /mnt/d/confluent-7.8.2/etc/kafka/zookeeper.properties
```

**Tab 2 — Broker 1:**
```bash
kafka-server-start /mnt/d/confluent-7.8.2/etc/kafka/server-broker1.properties
```

**Tab 3 — Broker 2:**
```bash
kafka-server-start /mnt/d/confluent-7.8.2/etc/kafka/server-broker2.properties
```

**Tab 4 — Verify:**
```bash
kafka-topics --list --bootstrap-server localhost:9092
```

---

## Certifications Target

- [ ] CCAAK — Confluent Certified Administrator for Apache Kafka
- [ ] CCDAK — Confluent Certified Developer for Apache Kafka
