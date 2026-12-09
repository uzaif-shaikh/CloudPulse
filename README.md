<div align="center">

# ☁️ CloudPulse

### Dockerized Cloud Infrastructure Monitoring & Alerting System

A lightweight, self-hosted, CloudWatch-style monitoring platform. Python agents on AWS EC2 instances stream CPU, memory, disk and network metrics to a central Dockerized server that stores them, raises threshold-based alerts and shows everything on one live dashboard.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

[Demo](#-demo) · [Features](#-features) · [Screenshots](#-screenshots) · [Architecture](#-architecture) · [Getting Started](#-getting-started) · [Roadmap](#-project-status--roadmap)

</div>

---

## 📖 Overview

Keeping cloud servers healthy usually means logging in over SSH or relying on a managed service tied to one vendor. **CloudPulse** shows how a monitoring service works from the inside: a small Python agent runs on each EC2 instance, sends metrics to a central API every 10 seconds, and the dashboard turns them into server status, usage bars and alerts. It does **not** use AWS CloudWatch to collect metrics.

Built as an MCA final year project.

## 🎬 Demo

<div align="center">

[![Watch the CloudPulse demo](docs/demo-thumbnail.png)](https://youtu.be/YOUR_VIDEO_ID)

▶️ **Click to watch the demo video**

</div>

<!--
  TIP: to play the video directly on GitHub instead of linking out, edit this README on github.com,
  drag your .mp4 into the editor, and replace the thumbnail block above with the URL GitHub generates:
  https://github.com/user-attachments/assets/xxxxxxxx
-->

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📡 | **Agent-based collection** | Python agent on every EC2 instance reports CPU, memory, disk, network and system status every 10 seconds |
| 🖥️ | **Central dashboard** | Totals for online, warning and offline servers, per-server usage bars and recent alerts in one view |
| 🚨 | **Threshold alerts** | Warnings when CPU, memory or disk usage crosses a limit; limits are editable in **Settings** |
| 🔐 | **Authentication** | Registration and login with hashed passwords; only signed-in users can open the dashboard |
| 🐳 | **Dockerized server** | Backend API, database and dashboard run in containers and deploy the same way on any host |
| 🧩 | **Modular backend** | Flask application factory with blueprints for auth, settings and users |

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/login.png" alt="Login"><br><sub><b>Login</b></sub></td>
    <td width="50%"><img src="docs/screenshots/register.png" alt="Registration"><br><sub><b>Registration</b></sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Dashboard with live metrics" width="100%"><br>
  <sub><b>Dashboard</b>: live server status, usage bars and recent alerts</sub>
</p>

<p align="center">
  <img src="docs/screenshots/servers.png" alt="Servers page" width="100%"><br>
  <sub><b>Servers</b>: records streaming in from the agents</sub>
</p>

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Settings and alert thresholds" width="100%"><br>
  <sub><b>Settings</b>: profile and configurable alert thresholds</sub>
</p>

<details>
<summary><b>More screens</b> (Reports, Users)</summary>
<br>

<p align="center">
  <img src="docs/screenshots/reports.png" alt="Weekly report" width="100%"><br>
  <sub><b>Reports</b>: weekly summary (sample data for now)</sub>
</p>

<p align="center">
  <img src="docs/screenshots/users.png" alt="Users" width="100%"><br>
  <sub><b>Users</b>: roles and status (sample data for now)</sub>
</p>

</details>

## 🏗️ Architecture

<p align="center">
  <img src="docs/screenshots/architecture.png" alt="CloudPulse system architecture" width="90%">
</p>

**How data flows**

1. **Collect**: the agent on each EC2 instance reads CPU, memory, disk, network and status.
2. **Send**: it posts the record to the central API at `/api/metrics`.
3. **Store**: the Flask backend saves it in the database and replies with the stored record id.
4. **Evaluate**: values are checked against the configured thresholds and alerts are raised.
5. **Display**: the dashboard reads the stored data for signed-in users.

<details>
<summary><b>Live on AWS</b> (deployment, agent logs, CloudWatch comparison)</summary>
<br>

<p align="center">
  <img src="docs/screenshots/ec2-instances.png" alt="EC2 instances" width="100%"><br>
  <sub>EC2 instances used for the central server and the monitored server (ap-southeast-2)</sub>
</p>

<p align="center">
  <img src="docs/screenshots/agent-terminal.png" alt="Agent running on EC2" width="70%"><br>
  <sub>Agent sending metrics to the central API; each line is a record accepted by the server</sub>
</p>

<p align="center">
  <img src="docs/screenshots/cloudwatch-graphs.png" alt="AWS CloudWatch graphs" width="100%"><br>
  <sub>AWS CloudWatch graphs for the same categories of metrics (CPU, memory, disk, network, status checks)</sub>
</p>

</details>

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Agent | Python, `requests` |
| Backend | Python, Flask (application factory, blueprints) |
| Database | SQLite (`instance/cloudpulse.db`) |
| Frontend | HTML, CSS, JavaScript with a shared sidebar layout |
| Packaging | Docker, Docker Compose |
| Cloud | AWS EC2 |

## 🚀 Getting Started

### Prerequisites

- An AWS account with at least two EC2 instances (one for the central server, one or more to monitor)
- Docker and Docker Compose on the central server
- Python 3 on every monitored instance
- Security group on the central server allowing inbound **TCP 5000**

### 1. Start the central server

```bash
git clone https://github.com/<your-username>/CloudPulse.git
cd CloudPulse
docker compose up -d --build
```

Open `http://<central-server-public-ip>:5000`, register an account and sign in.

### 2. Start an agent on each monitored instance

```bash
# copy monitoring_agent.py to the instance, then:
pip3 install requests

# in monitoring_agent.py, point the agent at the central server's private IP
# API_URL  = "http://<central-server-private-ip>:5000/api/metrics"
# INTERVAL = 10

python3 -u monitoring_agent.py
```

You should see a line like `Metrics saved successfully` every ~10 seconds, and the server appears on the dashboard. To keep the agent running after you close the terminal, use `nohup python3 -u monitoring_agent.py &`.

### Configuration

| Setting | Where | Default |
|---|---|---|
| Collection interval | `INTERVAL` in `monitoring_agent.py` | `10` seconds |
| API endpoint | `API_URL` in `monitoring_agent.py` | central server `:5000/api/metrics` |
| CPU / Memory / Disk thresholds | Dashboard → **Settings** | `90` / `70` / `90` (%) |

## 📊 Metrics Collected

| Metric | Shown on dashboard |
|---|---|
| CPU usage | Usage bar and alert |
| Memory usage | Usage bar and alert |
| Disk usage | Usage bar and alert |
| Network activity (sent / received) | Collected and stored |
| System status | Online, Warning or Offline label |

## 🗂️ Project Structure

```text
CloudPulse/
├── run.py                  # entry point
├── app/
│   ├── __init__.py         # application factory
│   ├── extensions.py       # shared extensions (database)
│   ├── models.py           # User model
│   ├── routes/             # blueprints: auth, settings, users, ...
│   └── templates/          # base.html, dashboard, servers, alerts, reports, settings, users
├── instance/
│   └── cloudpulse.db       # SQLite database
├── monitoring_agent.py     # agent for monitored instances
└── docker-compose.yml
```

## 🧭 Project Status & Roadmap

| Area | Status |
|---|---|
| Agent collection and `/api/metrics` ingestion | ✅ Done |
| Dashboard, Servers and Alerts with live data | ✅ Done |
| Threshold alerts with configurable limits | ✅ Done |
| Registration and login | ✅ Done |
| Docker deployment | ✅ Done |
| Add Server (currently a UI mock-up) | 🚧 Planned |
| Reports and Users pages wired to the database (currently sample data) | 🚧 Planned |
| One row per server on the Servers page (latest record) | 🚧 Planned |
| Email alerts (for example through Amazon SNS) | 💡 Idea |
| PostgreSQL, token-based agent authentication and HTTPS | 💡 Idea |

## 👤 Author

**Shaikh Uzaif Wasim**
MCA, Jawaharlal Nehru Engineering College, MGM University, Chh. Sambhajinagar

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/<your-username>)

---

<div align="center">

If you found this project useful, consider giving it a ⭐

</div>
