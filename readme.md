# 📊 DevOps Monitoring & Observability Stack

A complete, production-ready monitoring and observability setup using **Prometheus**, **Grafana**, **Loki**, and **Grafana Alloy** — deployed on Ubuntu 22.04 LTS. This repository includes automated setup scripts, a demo Flask application, and load generation tools to simulate real-world traffic and system activity.

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                      Web Node (web01)                    │
│                                                         │
│  ┌──────────────┐   ┌───────────────┐   ┌───────────┐  │
│  │  Titan App   │   │ Node Exporter │   │   Alloy   │  │
│  │ (Flask:5000) │   │  (port 9100)  │   │  (:12345) │  │
│  └──────┬───────┘   └──────┬────────┘   └─────┬─────┘  │
│         │ /metrics         │ /metrics          │        │
│         └──────────────────┴───────────────────┘        │
│                            │                            │
│              Scrapes metrics & tails logs               │
└────────────────────────────┬────────────────────────────┘
                             │
            ┌────────────────┴────────────────┐
            ▼                                 ▼
┌───────────────────┐               ┌──────────────────┐
│    Prometheus     │               │      Loki        │
│   (port 9090)     │               │   (port 3100)    │
│  Remote Write     │               │   Log storage    │
│  TSDB storage     │               │   & querying     │
└────────┬──────────┘               └────────┬─────────┘
         └──────────────┬───────────────────┘
                        ▼
              ┌──────────────────┐
              │     Grafana      │
              │   (port 3000)    │
              │  Dashboards &    │
              │  Visualizations  │
              └──────────────────┘
```

### Data Flow

- **Metrics**: Alloy scrapes Node Exporter (`:9100`) and Titan App (`:5000/metrics`) → remote-writes to Prometheus (`:9090`)
- **Logs**: Alloy tails `/var/log/titan/*.log` → pushes to Loki (`:3100/loki/api/v1/push`)
- **Visualization**: Grafana connects to both Prometheus (metrics datasource) and Loki (logs datasource) for unified dashboards

---

## 📁 Repository Structure

```
devops-monitoring/
├── images/                        # Screenshots of Prometheus, Grafana, EC2 setup
├── titan/                         # Demo Flask application (monitored app)
│   ├── app.py
│   └── requirments.txt
├── alloy-defaults                 # /etc/default/alloy — Alloy startup config
├── config-alloy                   # /etc/alloy/config.alloy — Alloy pipeline config
├── prometheus-setup.sh            # Installs and configures Prometheus v3.5.0
├── grafana-setup.sh               # Installs Grafana Enterprise v12.2.1
├── loki-setup.sh                  # Installs and configures Loki v3.5.7
├── web-setup.sh                   # Full web node setup (Node Exporter + Titan + Alloy)
├── load.sh                        # CPU/memory/disk stress generator
├── generate_multi_logs.sh         # Multi-app log file generator for Loki testing
├── WebsiteTest-main.sh            # Network load generator for main route (:5000/)
└── WebsiteTest-payment.sh         # Network load generator for /payment route
```

---

## ⚙️ Infrastructure Requirements

This stack is designed and tested for **3 separate Ubuntu 22.04 LTS servers** (e.g., AWS EC2 `t2.micro` or `t3.micro`):

| Server                      | Role                         | Key Ports         |
| --------------------------- | ---------------------------- | ----------------- |
| `prometheus`                | Metrics collection & storage | 9090              |
| `loki` (or same as Grafana) | Log aggregation              | 3100              |
| `grafana`                   | Visualization                | 3000              |
| `web01`                     | App + Node Exporter + Alloy  | 5000, 9100, 12345 |

> **Tip:** For a minimal setup, Prometheus, Grafana, and Loki can run on the same server. However, keep `web01` separate to accurately simulate a monitored target node.

---

## 🚀 Setup Guide

### Step 1 — Prometheus

Run on your **Prometheus server**:

```bash
chmod +x prometheus-setup.sh
sudo ./prometheus-setup.sh
```

**What it does:**

- Downloads and installs Prometheus `v3.5.0` to `/usr/local/bin/`
- Creates a dedicated `prometheus` system user and group
- Sets up config at `/etc/prometheus/prometheus.yml` with subdirectories for `rules/` and `files_sd/`
- Creates and enables a `systemd` service (`prometheus.service`)
- Enables `--web.enable-remote-write-receiver` so Alloy can push metrics to it
- Data is persisted at `/var/lib/prometheus`

**Verify:**

```bash
systemctl status prometheus
curl http://localhost:9090/-/healthy
```

Access Prometheus UI at: `http://<PrometheusIP>:9090`

---

### Step 2 — Loki

Run on your **Loki server**:

```bash
chmod +x loki-setup.sh
sudo ./loki-setup.sh
```

**What it does:**

- Downloads and installs Loki `v3.5.7` binary
- Creates a `loki` system user and group
- Writes config to `/etc/loki/config.yml`:
  - Filesystem storage backend (chunks at `/var/lib/loki/chunks`)
  - Schema `v13` with TSDB index
  - Single-binary mode with in-memory ring
- Creates and enables a `systemd` service (`loki.service`)
- Opens UFW port `3100/tcp`

**Verify:**

```bash
systemctl status loki
curl http://localhost:3100/ready
```

> **Note:** The script waits 120 seconds after starting Loki before checking readiness — this is intentional to allow initialization.

---

### Step 3 — Grafana

Run on your **Grafana server**:

```bash
chmod +x grafana-setup.sh
sudo ./grafana-setup.sh
```

**What it does:**

- Installs Grafana Enterprise `v12.2.1` from the official `.deb` package
- Installs dependencies: `adduser`, `libfontconfig1`, `musl`
- Enables and starts `grafana-server` as a systemd service

**Verify:**

```bash
systemctl status grafana-server
```

Access Grafana UI at: `http://<GrafanaIP>:3000`
Default credentials: `admin` / `admin` (you will be prompted to change on first login)

**Add data sources in Grafana:**

1. **Prometheus** → `http://<PrometheusIP>:9090`
2. **Loki** → `http://<LokiIP>:3100`

---

### Step 4 — Web Node (web01)

Run on your **web/application server**:

```bash
chmod +x web-setup.sh
sudo ./web-setup.sh
```

This is the main setup script. It performs the following in sequence:

#### 4.1 System Preparation

- Sets hostname to `web01`
- Updates and upgrades all packages
- Installs `zip`, `unzip`, `stress`, `stress-ng`

#### 4.2 Node Exporter

- Downloads and installs Node Exporter `v1.10.2` to `/var/lib/node/`
- Runs under the `prometheus` system user
- Creates and enables `node.service` (systemd)
- Exposes system metrics at `:9100/metrics`

#### 4.3 Titan App (Demo Flask Application)

- Clones this repository from GitHub
- Deploys the Titan Flask app to `/opt/titan/`
- Sets up a Python virtual environment and installs dependencies
- Creates `/var/log/titan/` for application log output
- Runs as `www-data` user via `titan.service` (systemd) on port `5000`

#### 4.4 Load Generation

- Downloads `load.sh` and `generate_multi_logs.sh` to `/usr/local/bin/`
- Starts both scripts in the background via `nohup`

#### 4.5 Alloy (Metrics & Logs Collector)

- Installs Grafana Alloy via the official APT repository
- Writes the Alloy pipeline config to `/etc/alloy/config.alloy`
- Writes startup options to `/etc/default/alloy`
- Enables the Alloy UI at `:12345`

#### 4.6 UFW Firewall

Opens the following ports:

| Port      | Service         |
| --------- | --------------- |
| 22/tcp    | SSH             |
| 5000/tcp  | Titan Flask App |
| 9100/tcp  | Node Exporter   |
| 12345/tcp | Alloy UI        |

**Verify all services:**

```bash
systemctl status node titan alloy
curl http://localhost:5000/metrics
curl http://localhost:9100/metrics
```

---

## ⚡ Load Generation Scripts

These scripts generate realistic traffic and system load for dashboard testing.

### `load.sh` — System Stress (CPU / Memory / Disk)

Runs continuously on `web01`, applying gentle randomized stress tuned for small instances (`t2.micro`):

- **CPU**: 1 worker core
- **Memory**: 50–100 MB stress via `stress-ng`
- **Disk**: 50–150 MB write/read bursts via `dd`
- **Duration**: 15–35 seconds per cycle, with 10–20 second cooldowns

This populates Prometheus metrics like `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, and `node_disk_io_time_seconds_total`.

```bash
# Run manually (already started by web-setup.sh)
sudo bash /usr/local/bin/load.sh &
```

---

### `generate_multi_logs.sh` — Multi-App Log Generator

Writes randomized structured logs to `/var/log/titan/app1.log`, `app2.log`, and `app3.log` in Apache log format.

- **Log levels**: `INFO`, `WARNING`, `ERROR`
- **Log interval**: 1–3 seconds per entry, per app
- **Format**: `<IP> - - [timestamp] "LEVEL [appN]: Message"`

Example output:

```
192.168.47.203 - - [23/May/2026:20:15:32 +0530] "ERROR [app1]: Database connection failed"
192.168.112.5  - - [23/May/2026:20:15:34 +0530] "INFO  [app2]: Request served successfully"
```

Alloy tails these files and ships them to Loki. In Grafana, use LogQL to filter:

```logql
{job="titan"} |= "ERROR"
```

---

### `WebsiteTest-main.sh` — HTTP Load for Main Route

Sends continuous HTTP requests to the Titan app's main route with alternating high and low intensity periods.

```bash
# Edit the script first — set your web01 IP
# Replace: MentionWebServerIPHere → <web01-IP>
sudo bash WebsiteTest-main.sh
```

| Phase     | Duration | Request Delay |
| --------- | -------- | ------------- |
| High Load | 1–3 min  | 0.1–1 second  |
| Low Load  | 1–4 min  | 1–3 seconds   |

Run this from a **separate machine** (e.g., your local machine or another EC2 instance) to simulate external traffic.

---

### `WebsiteTest-payment.sh` — HTTP Load for Payment Route

Same behavior as `WebsiteTest-main.sh` but targets the `/payment` endpoint on port `80`. Useful for simulating payment-related traffic patterns and testing route-specific metrics.

```bash
# Replace: MentionWebServerIPHere → <web01-IP>
sudo bash WebsiteTest-payment.sh
```

---

## 🔧 Alloy Configuration

### `config-alloy` (`/etc/alloy/config.alloy`)

The Alloy pipeline is split into two functions:

**Metrics Collection → Prometheus:**

```alloy
// Scrapes Titan app metrics from :5000/metrics
prometheus.scrape "metrics_5000" { ... }

// Scrapes Node Exporter or other metrics from :8080/metrics
prometheus.scrape "metrics_default" { ... }

// Remote writes all scraped metrics to Prometheus
prometheus.remote_write "default" {
  endpoint { url = "http://PrometheusIP:9090/api/v1/write" }
}
```

**Log Collection → Loki:**

```alloy
// Discovers log files under /var/log/titan/
local.file_match "titan_logs" { path_targets = [{ __path__ = "/var/log/titan/*.log" }] }

// Tails the log files and forwards to Loki
loki.source.file "log_scrape" { ... }

loki.write "loki" {
  endpoint { url = "http://LokiIP:3100/loki/api/v1/push" }
}
```

> **Before running `web-setup.sh`**, replace `PrometheusIP` and `LokiIP` in `config-alloy` (or `web-setup.sh`) with your actual server IPs.

### `alloy-defaults` (`/etc/default/alloy`)

Controls Alloy's startup behavior:

```bash
CONFIG_FILE="/etc/alloy/config.alloy"
CUSTOM_ARGS="--server.http.listen-addr=0.0.0.0:12345"
RESTART_ON_UPGRADE=true
```

Access the Alloy UI at: `http://<web01-IP>:12345`

---

## 🐍 Titan App

The `titan/` directory contains a demo Flask application (`app.py`) that:

- Serves HTTP requests on port `5000`
- Exposes a `/metrics` endpoint compatible with Prometheus scraping
- Has a `/payment` route for simulating payment traffic
- Writes structured logs to `/var/log/titan/` for Loki collection

The app is intentionally simple — its purpose is to generate realistic HTTP request metrics (`http_requests_total`, response latency histograms, etc.) and application logs that can be visualized in Grafana.

---

## 📋 Pre-flight Checklist

Before running any setup script, ensure:

- [ ] All servers are running **Ubuntu 22.04 LTS**
- [ ] You have **root/sudo access** on all servers
- [ ] **Security groups / firewall rules** allow the required ports between servers (see port table above)
- [ ] Replace all placeholder IPs in scripts:
  - `PrometheusIP` → your Prometheus server's private/public IP
  - `LokiIP` → your Loki server's private/public IP
  - `MentionWebServerIPHere` → your `web01` server's IP (in WebsiteTest scripts)
- [ ] Internet access is available on all servers (for package downloads)

---

## 🔍 Verification Commands

After full setup, run these to confirm everything is healthy:

```bash
# On Prometheus server
curl http://<PrometheusIP>:9090/-/healthy
curl http://<PrometheusIP>:9090/api/v1/targets   # should show web01 targets

# On Loki server
curl http://<LokiIP>:3100/ready
curl http://<LokiIP>:3100/metrics | grep loki_build_info

# On web01
systemctl status node titan alloy
curl http://localhost:9100/metrics | grep node_cpu
curl http://localhost:5000/metrics

# Alloy UI
open http://<web01-IP>:12345
```

---

## 📌 Port Reference

| Component     | Host              | Port  | Purpose                            |
| ------------- | ----------------- | ----- | ---------------------------------- |
| Prometheus    | prometheus server | 9090  | Metrics UI & remote write receiver |
| Loki          | loki server       | 3100  | Log push & query API               |
| Grafana       | grafana server    | 3000  | Dashboard UI                       |
| Titan App     | web01             | 5000  | Demo Flask app + `/metrics`        |
| Node Exporter | web01             | 9100  | Host system metrics                |
| Alloy UI      | web01             | 12345 | Alloy pipeline management UI       |

---

## 🛠️ Troubleshooting

**Prometheus not receiving metrics from Alloy**

- Verify `--web.enable-remote-write-receiver` flag is set in `prometheus.service`
- Confirm `PrometheusIP` in `config.alloy` is correct and port `9090` is reachable from `web01`

**Loki not receiving logs**

- Check Alloy logs: `journalctl -u alloy -f`
- Verify `/var/log/titan/*.log` files exist and are being written to
- Confirm `LokiIP:3100` is reachable from `web01`

**Titan app not starting**

- Check: `journalctl -u titan -f`
- Verify Python venv at `/opt/titan/venv/` is intact
- Ensure `www-data` has write access to `/var/log/titan/`

**Grafana shows no data**

- Confirm datasources are added: Prometheus at `:9090`, Loki at `:3100`
- Check Grafana datasource test (Settings → Data Sources → Test)

---

## 📄 License

MIT License — free to use, modify, and distribute for educational and production purposes.

---

_Built for learning DevOps observability practices. Contributions and improvements are welcome._
