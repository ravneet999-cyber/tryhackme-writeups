# Introduction to SIEM - TryHackMe Writeup

**Path:** SOC L1 > Core SOC Solutions
**Platform:** TryHackMe
**Difficulty:** Easy
**Topics:** SIEM, Log Sources, Log Ingestion, Detection Rules, Alert Analysis

---

## Overview

A **SIEM (Security Information and Event Management)** is the core tool a SOC analyst uses. It collects logs from many devices, converts them into one consistent format, correlates them, and raises alerts when detection rules match.

This room covers:

- Types of log sources
- Problems with analyzing isolated logs
- Why a SIEM is needed and its core features
- How logs are ingested
- How detection rules create alerts, and how alerts are investigated

---

## 1. Log Sources

A **log source** is any device that generates logs. There are two categories.

| Type | What it records | Devices | Examples |
|------|-----------------|---------|----------|
| **Host-centric** | Activity inside one machine | Windows, Linux, servers | File access, login attempts, process execution, registry changes, PowerShell |
| **Network-centric** | Activity between machines or with the internet | Firewalls, IDS/IPS, routers | SSH, FTP, web traffic, VPN, network file sharing |

**Quick rule:** inside the machine = host-centric. Travelling across the network = network-centric.

---

## 2. Problems With Isolated Logs

1. **Numerous log sources** - hundreds of events per second across many devices.
2. **No centralization** - logs stay on each machine, so you must SSH/RDP into each one.
3. **Limited context** - one log alone cannot tell the whole story (for example, a normal file access that actually follows lateral movement).
4. **Limited analysis** - humans cannot manually review everything and will miss events.
5. **Format issues** - every log source uses a different format.

---

## 3. What a SIEM Provides

| Feature | Description |
|---------|-------------|
| **Centralized log collection** | Logs from endpoints, servers and firewalls are sent to one place via agents, APIs or other collectors |
| **Normalization** | **Parsing** splits a log into fields; **normalization** converts all logs into one consistent format |
| **Correlation** | Links events from different sources to find patterns |
| **Real-time alerting** | Alerts fire when detection rule conditions are met |
| **Dashboards and reporting** | Summaries such as failed logins, events ingested, rules triggered, top domains |

**Correlation example (Haris):** a VPN login from a never-before-used IP, then shared drive access, then a PowerShell script, then an outbound connection. Each looks harmless alone, but together they point to possible **data exfiltration using compromised VPN credentials**.

---

## 4. Log Sources In Practice

**Windows:** logs are viewed in *Event Viewer*, and each activity type has a unique **Event ID**.

**Linux:** logs are stored under `/var/log`:

| Location | Contents |
|----------|----------|
| `/var/log/httpd` | HTTP request/response and error logs |
| `/var/log/cron` | Cron job events |
| `/var/log/auth.log`, `/var/log/secure` | Authentication logs |
| `/var/log/kern` | Kernel events |

**Apache log line breakdown:**

```
192.168.21.200 - - [21/March/2022:10:17:10 -0300] "GET /cgi-bin/try/ HTTP/1.0" 200 3395 "-" "Mozilla/5.0 ..."
```

- `192.168.21.200` - client IP
- `[21/March/2022:10:17:10 -0300]` - timestamp
- `"GET /cgi-bin/try/ HTTP/1.0"` - request
- `200` - status code (success)
- `3395` - response size in bytes
- Last field - user agent

---

## 5. Log Ingestion Methods

| Method | How it works |
|--------|--------------|
| **Agent / Forwarder** | Lightweight program on the endpoint sends logs to the SIEM (Splunk calls it a forwarder) |
| **Syslog** | Protocol that sends real-time log data from systems to a central destination |
| **Manual upload** | Upload offline log files for quick analysis (Splunk, ELK) |
| **Port-forwarding** | SIEM listens on a port and endpoints forward data to it |

---

## 6. Detection Rules

A detection rule is IF-THEN logic that watches **field values** in normalized logs.

**Example rules**

- 5 failed logins in 10 seconds -> *Multiple Failed Login Attempts*
- Successful login after many failures -> *Successful Login After Multiple Login Attempts*
- USB plugged in (when restricted by policy) -> *USB Usage*
- Outbound traffic over 25 MB -> *Possible Data Exfiltration*

**Use case 1 - Event log cleared**

```
IF  Log source = WinEventLog
AND EventID    = 104
THEN ALERT "Event Log Cleared"
```

**Use case 2 - whoami execution**

```
IF  Log source     = WinEventLog
AND EventCode      = 4688
AND NewProcessName contains "whoami"
THEN ALERT "WHOAMI command Execution DETECTED"
```

Key Event IDs: **104** = event log cleared, **4688** = process creation.

---

## 7. Alert Investigation

When an alert fires, the analyst opens the triggering events, checks which rule conditions matched, and decides:

| Verdict | Meaning | Actions |
|---------|---------|---------|
| **True Positive** | Real malicious activity | Investigate further, contact the asset owner, isolate the infected host, block the suspicious IP |
| **False Positive** | Harmless activity wrongly flagged | Tune the rule to prevent repeats |

---

## Room Questions

| Question | Answer |
|----------|--------|
| Is registry-related activity host-centric or network-centric? | Host-centric |
| Is VPN-related activity host-centric or network-centric? | Network-centric |
| In which location within a Linux environment are HTTP logs stored? | `/var/log/httpd` |
| Which Event ID is generated when event logs are removed? | 104 |
| What type of alert may require tuning? | False Positive |

---

## Practical Lab

After clicking **Start Suspicious Activity**, an alert is triggered.

**Method**

1. Open the alert and view the event that triggered it.
2. Note the process name, `UserName` and `HostName` fields.
3. Open the rule and compare its keyword with the process to see which term matched.
4. Decide whether it is a True or False Positive based on whether the activity is expected.
5. Choose the action that fits your verdict to reveal the flag.

| Question | Answer |
|----------|--------|
| Process that caused the alert | `<your answer>` |
| User responsible | `<your answer>` |
| Hostname of the suspect user | `<your answer>` |
| Term that matched the rule | `<your answer>` |
| True Positive or False Positive | `<your answer>` |
| Flag | `THM{...}` |

---

## Key Takeaways

- Logs are scattered, inconsistent and too many to review manually, so a SIEM centralizes them.
- Parsing and normalization make fields searchable, which detection rules depend on.
- Correlation reveals attack patterns that single logs hide.
- Rules create alerts; analysts classify them as True or False Positives and respond or tune.

## Next Rooms

- Junior Security Analyst Intro
- Splunk: The Basics
- Incident Handling with Splunk
- Benign
- Investigating with Splunk
- Investigating with ELK
- ItsyBitsy
