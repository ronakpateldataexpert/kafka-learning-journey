# Step 02 — Confluent Platform 7.8.2 Installation

## Goal
Install Confluent Platform 7.8.2 from tar.gz on WSL2 Ubuntu.
No Docker — real install to simulate production RHEL 9 environment.

---

## 1. Download Confluent Platform
```bash
wget https://packages.confluent.io/archive/7.8/confluent-7.8.2.tar.gz -P /mnt/d/
```

---

## 2. Extract and Clean Up
```bash
tar -xzf /mnt/d/confluent-7.8.2.tar.gz -C /mnt/d/
rm /mnt/d/confluent-7.8.2.tar.gz
```

Installed to: `/mnt/d/confluent-7.8.2/`

---

## 3. Configure PATH

Add to ~/.bashrc:
```bash
export CONFLUENT_HOME=/mnt/d/confluent-7.8.2
export PATH=$PATH:$CONFLUENT_HOME/bin
```

Apply:
```bash
source ~/.bashrc
```

---

## 4. Verify
```bash
kafka-topics --version
```

Expected output:
```
7.8.2-ce
```

---

## 5. Create Data Directories
```bash
mkdir -p /mnt/d/kafka-data/zookeeper
mkdir -p /mnt/d/kafka-data/broker1
mkdir -p /mnt/d/kafka-data/broker2
mkdir -p /mnt/d/kafka-logs/zookeeper
mkdir -p /mnt/d/kafka-logs/broker1
mkdir -p /mnt/d/kafka-logs/broker2
```

---

## Result

| Item | Value |
|------|-------|
| Install path | /mnt/d/confluent-7.8.2 |
| Version | 7.8.2-ce |
| Data root | /mnt/d/kafka-data/ |
| Logs root | /mnt/d/kafka-logs/ |
