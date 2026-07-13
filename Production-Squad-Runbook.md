# Production Squad Runbook

> **Stay calm.** If you are Production Squad and facing a production issue, use this high-scannability guide to diagnose, isolate, and mitigate the failure step-by-step.

---
## Table of Contents
- [Production Squad Runbook](#production-squad-runbook)
  - [🚦 Triage Matrix: Where Do I Begin?](#-triage-matrix-where-do-i-begin)
  - [🧭 Initial Diagnostic Flows](#-initial-diagnostic-flows)
    - [1. Total Outage or Maintenance Mode](#1-total-outage-or-maintenance-mode)
    - [2. Service Degradation (Slowness)](#2-service-degradation-slowness)
    - [3. Application Errors / Errbit Spikes](#3-application-errors--errbit-spikes)
  - [🛠️ Common Incidents, Diagnostics & Solutions](#%EF%B8%8F-common-incidents-diagnostics--solutions)
    - [🚨 Ruby Gem Version Conflicts](#-ruby-gem-version-conflicts)
    - [🚨 Severe Backend Performance Degradation](#-severe-backend-performance-degradation)
    - [🚨 Sphinx Process Terminated (Search Down)](#-sphinx-process-terminated-search-down)
  - [➕ Contributing: Adding New Incidents](#-contributing-adding-new-incidents)

---

## 🚦 Triage Matrix: Where Do I Begin?

Identify your primary symptom below to jump directly to its action path:

1. **[Is build.opensuse.org completely down or in Maintenance Mode?](#1-total-outage-or-maintenance-mode)**
2. **[Is the site up but running extremely slow (Service Degradation)?](#2-service-degradation-slowness)**
3. **[Are users reporting specific errors, or are exceptions spiking on Errbit?](#3-application-errors--errbit-spikes)**

---

## 🧭 Initial Diagnostic Flows

### 1. Total Outage or Maintenance Mode
* **Step 1 (Max Priority):** Declare an incident immediately on Slack by following the [Incident Management Protocol](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol). **Inform the team and users first, troubleshoot second.**
* **Step 2:** Log into the machine to evaluate basic system state and inspect the Passenger logs:
    ```bash
    ssh obs
    
    # Check system uptime to identify recent reboots
    uptime
    
    # Live-inspect Passenger/Apache error logs
    less /var/log/apache2/passenger_log
    ```

### 2. Service Degradation (Slowness)
* **Step 1:** Analyze the Grafana alert on Slack. Check if it targets Backend Performance or Passenger instance capacity. *(Note: All Grafana timestamps are in **UTC**)*.
* **⚠️ False Positives:** Ignore Grafana alerts stating `Datasource Error`. These indicate monitoring infrastructure issues (Influxdb/Grafana), not an application outage.
* **Step 2:** Identify high-volume or malicious traffic patterns using the **Poor Man's Analytics** tools detailed in the [build.opensuse.org Wiki](https://github.com/openSUSE/open-build-service/wiki/build.opensuse.org#poor-mans-analytics-with-awk). Use those scripts to isolate:
    * Spikes from a single IP/Host or User within a short time frame.
    * Excessive hits hitting the exact same Controller endpoint.
    * Long-running requests (verify the duration field).

### 3. Application Errors / Errbit Spikes
* **Step 1:** Open **Errbit** and analyze the stack backtrace to isolate code-level bugs.
* **Step 2:** Cross-reference the timeline with the latest production release commits via the [OBS GitHub Deployments Dashboard](https://github.com/openSUSE/open-build-service/deployments).

---

## 🛠️ Common Incidents, Diagnostics & Solutions

### 🚨 Ruby Gem Version Conflicts
* **Symptom:** App drops into Maintenance Mode immediately following a deployment. Passenger fails to initialize.
* **Root Cause:** Incompatibility between system-installed gems and the OBS `Gemfile` (Ruby prohibits loading two distinct versions of the same gem within a single process).
* **Mitigation (Choose one):**
    * **Option A (Rollback):** Revert to the previous stable deployment commit and lock (*pin*) the stable gem version in the `Gemfile`.
    * **Option B (System Upgrade):** Explicitly update the system-level gem package via `zypper`:
        ```bash
        zypper in ruby3.4-rubygem-webrick-1.9.2
        ```

---

### 🚨 Severe Backend Performance Degradation
* **Symptom:** Slack alerts trigger for `Backend performance`. System experiences high load or potential DoS.
* **Diagnostic:** Locate and read the active or compressed historical production logs:
    ```bash
    # Current log
    less api/log/production.log
    
    # Compressed historical log (example date)
    xzless api/log/production.log-20251128.xz
    ```
* **Solution:**
    * Coordinate with the **Buildops** team to execute firewall IP blocks.
    * If traffic is internal, contact the responsible OBS users to throttle or optimize their automated tasks.

---

### 🚨 Sphinx Process Terminated (Search Down)
* **Symptom:** Application search functionality fails completely.
* **Diagnostic:** Query `journalctl` to verify if the process was terminated:
    ```bash
    journalctl -u obs-sphinx.service --since "1 day ago"
    # Look for: "obs-sphinx.service: Killing process XXXXX with signal SIGKILL"
    ```
* **Solution:** Restart the systemd unit:
    ```bash
    systemctl restart obs-sphinx.service
    ```
---

## ➕ Contributing: Adding New Incidents
To add a new incident to this runbook, please follow the established formatting structure to maintain scannability during an outage. Use the `🚨 Incident Name` and clearly define the **Symptom**, **Root Cause**, and **Mitigation/Solution** using a clean bulleted list. If applicable, wrap any diagnostic or recovery commands. Don't forget to update the **Triage Matrix** at the top of the page if the new incident introduces a major new symptom category.