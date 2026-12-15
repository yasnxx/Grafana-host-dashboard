# 📊 MaaS – Grafana Infrastructure Monitoring

A centralized **Monitoring as a Service (MaaS)** dashboard built using **Grafana 13.1.3** and **Zabbix** to monitor infrastructure performance, resource utilization and host health.

## 🚀 Overview

The dashboard provides a consolidated view of infrastructure monitoring through interactive visualizations, tables and dynamic filters.

### ✨ Key Features

- 🖥️ CPU, Memory & Disk Utilization Monitoring
- 📈 Infrastructure Performance Charts
- 🔝 Top 5 CPU, Memory & Disk Usage
- ⚙️ CPU & Memory Consuming Process Monitoring
- 🚨 Overall High-Utilization Monitoring
- ☁️ AWS Host Inventory and Instance Metadata
- 💾 Linux & Windows Disk Monitoring
- 🕒 Last Data Check and Monitoring Freshness
- 🎛️ Dynamic Filtering with 9 Dashboard Variables

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Grafana 13.1.3 | Dashboard Visualization |
| Zabbix | Infrastructure Monitoring |
| Zabbix Datasource Plugin | Grafana Integration |
| AWS | Instance Metadata |

## 🏗️ Architecture

```text
Infrastructure
      ↓
  Zabbix Server
      ↓
Grafana Zabbix Datasource
      ↓
MaaS Monitoring Dashboard
      ↓
CPU • Memory • Disk • Processes
      ↓
Host Inventory & Utilization
```

## 📸 Dashboard Screenshots

### 1. Infrastructure Monitoring Overview
![MaaS Dashboard Overview](assets/screenshots/dashboard-overview.png)

### 2. Resource Utilization
![CPU and Memory Monitoring](assets/screenshots/resource-utilization.png)

### 3. Host Inventory & Monitoring
![Host Inventory](assets/screenshots/host-inventory.png)

## 📌 Dashboard Components

| Component | Description |
|---|---|
| CPU Monitoring | CPU utilization and trends |
| Memory Monitoring | Memory consumption |
| Disk Monitoring | Linux and Windows disk usage |
| Process Monitoring | Top CPU and memory-consuming processes |
| High Utilization | Infrastructure-wide resource monitoring |
| Host Inventory | CPU, memory, disk and AWS metadata |
| Data Freshness | Last monitoring data check |

## 🎯 Monitoring Thresholds

| Utilization | Status |
|---|---|
| Below 80% | 🟢 Normal |
| 80–89% | 🟡 Warning |
| 90% and above | 🔴 Critical |

## 🔌 Data Source Integration

Uses the **Alexander Zobnin Zabbix Datasource Plugin** to retrieve infrastructure metrics and host information.

Supported metrics include:
- CPU and Memory Utilization
- Filesystem Usage
- AWS Availability Zone and Private IP
- Client and Host Information
- Top CPU and Memory Processes
- Disk Reports

## 📁 Dashboard Information

| Property | Details |
|---|---|
| Dashboard | MaaS Infrastructure Monitoring |
| Grafana Version | 13.1.3 |
| Panels | 19 |
| Variables | 9 |
| Monitoring Backend | Zabbix |
| Dashboard UID | `5b3e30c0-c460-44a9-aced-285b640e8557` |

---

**MaaS – Monitoring as a Service** | Infrastructure Monitoring with Grafana & Zabbix
