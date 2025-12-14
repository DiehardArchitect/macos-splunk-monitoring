# macOS Security Monitoring with Splunk Cloud

A hands-on security monitoring project focused on understanding **endpoint security telemetry**, **SIEM workflows**, and **alert tuning** using macOS and Splunk Cloud.

This project goes beyond log collection and focuses on **why certain events matter, how they behave over time, and how to turn noise into signal**.

---

## Why I Built This

Most SIEM demos focus on servers or synthetic datasets.  
I wanted to work with a **real endpoint OS** that generates noisy, high-volume logs — the same challenge security teams face in practice.

I chose macOS to:
- Learn how endpoint logs differ from server logs
- Understand which events are security-relevant vs. routine OS noise
- Practice designing dashboards that provide *visibility*, not clutter
- Build and tune alerts that detect suspicious behavior without alert fatigue

The goal was to think like a SOC analyst, not just a tool operator.

---

## Architecture Overview

macOS Unified Logging System
│
▼
Python Log Forwarder
(Cron every 5 minutes)
│
▼
Splunk Cloud (HEC over HTTPS)
│
├─ Dashboards (Visibility & Baselines)
└─ Alerts (Detection & Investigation)


macOS Unified Logs are collected locally, normalized into a syslog-style format, and securely sent to Splunk Cloud using the HTTP Event Collector (HEC).

---

##  What This Project Demonstrates

This project was intentionally designed to showcase **security reasoning**:

- Working with **noisy endpoint telemetry**
- Identifying which macOS event categories are meaningful
- Establishing activity baselines using dashboards
- Understanding process-level event generation
- Designing alert thresholds to reduce false positives
- Automating collection without overloading the system

Everything here mirrors **real SOC monitoring patterns**.

---

## Dashboards Built (Observed Results)

The dashboards below are based on **live macOS data**, captured over a 60-minute window :contentReference[oaicite:1]{index=1}.

### 1️⃣ Event Volume Over Time
**Purpose:** Establish a baseline of endpoint activity  
**Insight:** Event volume fluctuates naturally; spikes correlate with OS services and login activity.

This helps distinguish *normal behavior* from anomalies.

---

### 2️⃣ Top Processes
**Purpose:** Identify which processes generate the most security events  
**Observed Results:**
- `osservice` — highest volume (expected background OS activity)
- `kernel` — system-level operations
- `login` — authentication-related events
- `Safari` — user-driven application activity

This view helps determine **where to focus investigations** instead of chasing noise.

---

### 3️⃣ Event Type Distribution
**Purpose:** Categorize security-related events  
**Observed Pattern:**
- Majority of events originate from OS services
- Authentication and kernel events represent smaller but more security-relevant portions
- Errors remain low-volume but high-signal

This reinforces why **not all events deserve alerts**.

---

### 4️⃣ Recent Security Events
**Purpose:** Live view for investigation  
Displays recent authentication attempts, kernel messages, warnings, and errors for quick triage.

---

## Alert Design & Logic

```spl
index=* sourcetype="macos:syslog"
(failed OR denied OR error)
(login OR authentication OR sudo)
| stats count by host
| where count > 5

Why This Alert Works

Focuses on authentication-related failures

Threshold-based to avoid alert fatigue

Designed to catch brute-force attempts or misconfigurations

Throttled to prevent duplicate alerts

This reflects real-world alert tuning, not default settings.

 Automation

Python-based log collection

Cron execution every 5 minutes

Event batching to limit ingestion volume

Local logging for troubleshooting and auditing

Automation was designed to balance visibility and system impact.

 Technologies Used
Category	Tool
SIEM	Splunk Cloud
Language	Python 3
Ingestion	HTTP Event Collector (HEC)
Automation	Cron
Queries	SPL
OS	macOS (Unified Logging System)
Security Considerations

All data transmitted over HTTPS

HEC tokens scoped to a single index

No credentials hardcoded in production usage

Forwarder activity logged locally

Security+ Objective Alignment
Objective	Applied Concept
4.3	Secure log transmission and endpoint monitoring
4.4	SIEM dashboards and alerting
4.8	Detection and incident identification
 Results

Hundreds of real endpoint events collected

4 operational dashboards created

1 tuned authentication alert

Fully automated monitoring pipeline

Reduced noise through categorization and thresholds

Future Improvements

Severity-based alerting

External notifications (Slack / Email)

CIM normalization

Expansion to cloud-hosted endpoints

 Author

Cornelius
Aspring Cloud Security Architect
SIEM • Endpoint Security • AWS

⭐ If this project helped you understand SIEM or endpoint security monitoring, feel free to star the repo.
