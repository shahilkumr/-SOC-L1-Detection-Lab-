# 🔐 SOC L1 Detection Lab (ELK + Wazuh + Suricata)

---

## 🚀 Project Overview

This project simulates a real-world **Security Operations Center (SOC L1)** environment where logs are collected, analyzed, and alerts are generated for detecting cyber attacks.

The lab demonstrates how a SOC analyst detects brute-force attacks using SIEM tools.

---

## 🧠 Objective

* Build a SOC monitoring environment
* Simulate real-world attack (SSH Brute Force)
* Detect malicious activity using logs
* Create alerting rules
* Perform basic incident analysis

---

## 🛠️ Tech Stack

| Tool          | Purpose                        |
| ------------- | ------------------------------ |
| Elasticsearch | Data storage & search engine   |
| Kibana        | Visualization & alerting       |
| Logstash      | Log processing pipeline        |
| Filebeat      | Log shipper                    |
| Wazuh         | Host-based intrusion detection |
| Suricata      | Network intrusion detection    |
| Hydra         | Attack simulation              |

---

## 🏗️ Architecture Diagram

```id="arch001"
          ┌──────────────┐
          │   Attacker   │
          │   (Hydra)    │
          └──────┬───────┘
                 │
                 ▼
        ┌─────────────────┐
        │   Kali System   │
        │ (Target + Logs) │
        └──────┬──────────┘
               │
       ┌───────▼────────┐
       │   Filebeat     │
       └──────┬────────┘
              │
       ┌──────▼────────┐
       │   Logstash    │
       └──────┬────────┘
              │
       ┌──────▼────────┐
       │ Elasticsearch │
       └──────┬────────┘
              │
       ┌──────▼────────┐
       │    Kibana     │
       │ (Detection)   │
       └───────────────┘
```

---

## ⚙️ Setup Steps

### 1️⃣ ELK Stack Setup

* Installed Elasticsearch
* Configured Kibana dashboard
* Verified cluster health

---

### 2️⃣ Log Collection (Filebeat)

* Installed Filebeat
* Configured to monitor system logs
* Forwarded logs to Logstash

---

### 3️⃣ Log Processing (Logstash)

* Created pipeline configuration
* Parsed incoming logs
* Sent structured logs to Elasticsearch

---

### 4️⃣ Wazuh Integration

* Installed Wazuh Manager
* Integrated with ELK Stack
* Enabled host-based threat detection

---

### 5️⃣ Suricata Setup

* Installed Suricata IDS
* Monitored network traffic
* Forwarded alerts to ELK

---

## ⚔️ Attack Simulation

### 🔴 SSH Brute Force Attack

```bash id="attack001"
hydra -l testuser -P pass.txt ssh://localhost
```

---

## 📊 Log Analysis

### ❌ Failed Login Logs

```id="log001"
Failed password for testuser from 127.0.0.1
```

---

### ✅ Successful Login Logs

```id="log002"
Accepted password for testuser from 127.0.0.1
```

---

## 🚨 Detection Rules

### 🔴 Failed Login Detection Rule

* Query: `"Failed password"`
* Condition: Multiple attempts in short time
* Purpose: Detect brute-force attack

---

### 🟢 Successful Login Detection Rule

* Query: `"Accepted password"`
* Condition: Trigger on successful login
* Purpose: Detect account compromise

---

## 📈 Alert Workflow

```id="flow001"
Attack → Logs Generated → Filebeat → Logstash → Elasticsearch → Kibana → Alert Triggered
```

---

## 📸 Screenshots

* ELK Dashboard
* Log ingestion proof
* Failed login detection
* Successful login detection
* Alert rules configuration

(All screenshots available in `/screenshots` folder)

---

## 📂 Project Structure

```id="struct001"
SOC-L1-Detection-Lab/
│
├── configs/        # Config files (Filebeat, Logstash, Wazuh)
├── logs/           # Extracted attack logs
├── rules/          # Detection rules
├── screenshots/    # Proof of execution
└── README.md
```

---

## 🎯 Key Achievements

✔ Built complete SOC lab environment
✔ Simulated brute-force attack
✔ Collected and analyzed logs
✔ Created detection rules
✔ Generated alerts in Kibana

---

## 🔍 SOC L1 Analyst Skills Demonstrated

* Log Analysis
* SIEM Monitoring
* Alert Detection
* Threat Identification
* Incident Investigation (Basic)

---

## 👨‍💻 Author

**SHAHIL KUMAR**

---

## ⭐ Final Note

This project demonstrates practical SOC L1 skills including detection, monitoring, and analysis of security events using industry-standard tools.