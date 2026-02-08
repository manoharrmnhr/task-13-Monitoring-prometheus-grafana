# TASK 13: Monitoring Basics Using Prometheus & Grafana

## 📌 Objective
The goal of this task is to understand **system observability** by implementing monitoring using **Prometheus** and **Grafana**. This includes collecting system metrics, visualizing them, and observing system behavior under load.

---

## 🛠 Tools Used
- **Prometheus** – Metrics collection and time-series database
- **Node Exporter** – Exposes system-level metrics
- **Grafana** – Metrics visualization and dashboards
- **Stress** – Tool to simulate system load

---

## 🧱 Architecture Overview
```
Linux VM
 ├── Node Exporter (port 9100)
 ├── Prometheus (port 9090)
 └── Grafana (port 3000)
```

---

## 🚀 Step-by-Step Implementation

### Step 1: Install Prometheus
```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.49.0/prometheus-2.49.0.linux-amd64.tar.gz
tar -xvf prometheus-2.49.0.linux-amd64.tar.gz
cd prometheus-2.49.0.linux-amd64
```

Start Prometheus:
```bash
./prometheus --config.file=prometheus.yml
```

Access Prometheus UI:
```
http://<VM-IP>:9090
```

---

### Step 2: Install Node Exporter
```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar -xvf node_exporter-1.7.0.linux-amd64.tar.gz
cd node_exporter-1.7.0.linux-amd64
./node_exporter
```

Verify metrics:
```
http://<VM-IP>:9100/metrics
```

---

### Step 3: Configure Prometheus to Scrape Metrics
Edit `prometheus.yml`:
```yaml
scrape_configs:
  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]
```

Restart Prometheus and verify target status under:
```
Status → Targets
```

---

### Step 4: Install Grafana
```bash
sudo apt update
sudo apt install -y grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Access Grafana:
```
http://<VM-IP>:3000
Username: admin
Password: admin
```

---

### Step 5: Connect Prometheus as Data Source
- Go to **Grafana → Settings → Data Sources → Add data source**
- Select **Prometheus**
- URL: `http://localhost:9090`
- Click **Save & Test**

---

### Step 6: Create Dashboard

#### Option 1: Import Ready-Made Dashboard
- Dashboard ID: **1860 (Node Exporter Full)**
- Grafana → Dashboards → Import → Enter ID → Import

#### Option 2: Sample PromQL Queries

CPU Usage:
```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Memory Usage:
```promql
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
```

Disk Usage:
```promql
(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes * 100
```

---

### Step 7: Simulate System Load
```bash
sudo apt install -y stress
stress --cpu 2 --timeout 60
```

Observe CPU spike in Grafana dashboards.

---

### Step 8: Export Dashboard
- Dashboard Settings → JSON Model → Export
- Save as `node-exporter-dashboard.json`

---

## 📸 Deliverables
- Screenshot of Grafana Dashboard
- `prometheus.yml`
- Exported dashboard JSON
- This README.md file

---

## 🧠 Key Learnings
- Prometheus uses a **pull-based model**
- Metrics are **time-series data**
- Grafana enables real-time observability
- Monitoring helps detect issues before outages

---

## ✅ Final Outcome
Successfully implemented system monitoring and gained a strong understanding of **observability in production environments**.
“I implemented monitoring using Prometheus and Grafana, scraped system metrics via Node Exporter, visualized CPU, memory, and disk usage, simulated load, and observed real-time metric changes to understand observability.”
