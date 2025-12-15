# grafana-dashboards-prod

Production-grade Grafana dashboards for monitoring **bare-metal / physical Linux servers**
using **Prometheus**.  
These dashboards are designed for **large-scale environments (100+ servers)** and focus on
**reliability, performance, and real-world troubleshooting**.

---

##  Technology Stack
- Grafana
- Prometheus
- Node Exporter
- JMX Exporter (for JVM-based applications)

---

##  Dashboards Included

### 1. Network Packet Drops (Bare Metal)
- RX / TX packet drops
- Interface-wise visibility
- Network error monitoring
- Ideal for physical NIC troubleshooting

### 2. Linux Node Health
- CPU usage (per-core & total)
- Memory & swap utilization
- Load average
- Uptime and process count

### 3. Disk IO & Latency
- Disk read/write latency
- IO utilization
- IO wait analysis

### 4. Filesystem Capacity
- Disk usage %
- Inode usage %
- Read-only filesystem detection

### 5. JVM Performance
- Heap & non-heap memory
- Garbage collection pauses
- Thread count
- Metaspace usage

### 6. Prometheus Self-Monitoring
- Scrape duration
- TSDB size growth
- Query latency
- Rule evaluation duration

---

## Key Features
- Designed specifically for **bare-metal infrastructure**
- Scalable dashboards using **Grafana template variables**
- Optimized **PromQL** queries for production usage
- Suitable for **DevOps / SRE / Monitoring Engineers**
- Alert-friendly metrics and visualizations

---

## Grafana Variables Used
- instance
- job
- device
- interface
- filesystem

---

## How to Use
1. Open Grafana → **Dashboards → Import**
2. Upload JSON from the `dashboards/` directory
3. Select **Prometheus** as the datasource
4. Choose the required server or interface using variables

---

## Use Cases
- Detect packet drops in physical NICs
- Identify disk IO bottlenecks
- Monitor JVM memory before OOM issues
- Ensure Prometheus stability
- Quickly troubleshoot infrastructure performance problems

---

## Author
DevOps Engineer  
Bare Metal | Monitoring | Prometheus | Grafana | Jenkins | Argo CD
