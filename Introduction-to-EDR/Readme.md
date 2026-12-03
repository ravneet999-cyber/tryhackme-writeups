# TryHackMe: Introduction to EDR

| | |
|---|---|
| **Platform** | TryHackMe |
| **Category** | Blue Team / SOC Analyst |
| **Difficulty** | Easy |
| **Topics** | EDR, Telemetry, Threat Detection, Incident Response, MITRE ATT&CK |

> This writeup is a summary of what I learned, written in my own words. It does not contain room answers or flags.

---

## Overview

This room introduces **Endpoint Detection and Response (EDR)**: why it exists, how it differs from antivirus, how its components work together, what data it collects, and how it detects and responds to threats.

---

## 1. Why EDR Exists

Traditional security focused on the **network perimeter** (firewalls, gateways). That worked when every device sat inside the office network. Remote work changed this: laptops now operate from homes, cafes and public Wi-Fi, outside the perimeter.

EDR solves this by protecting **the endpoint itself**, wherever it is. Examples of EDR products include CrowdStrike Falcon, SentinelOne, Microsoft Defender for Endpoint and Symantec EDR. Their architecture is broadly similar, and the room uses CrowdStrike Falcon for its demonstrations.

### The Three Pillars of EDR

| Pillar | What it does | Analogy |
|---|---|---|
| **Visibility** | Collects detailed activity data (processes, registry, files, user actions) and presents it as a process tree and timeline | CCTV camera |
| **Detection** | Identifies threats using signatures, behavior, ML and threat intelligence | Alarm |
| **Response** | Lets analysts act on a threat directly from the console | Security guard |

**Process tree:** each node is a process, and lines show parent-child relationships. Expanding a node shows its network connections, registry changes and file activity, which gives the analyst the full story behind an alert.

**Limitation:** EDR is host-focused. It sees what happens on each endpoint, but it is not a network-level detection tool. That is the job of firewalls, IDS/IPS and NDR.

---

## 2. Antivirus vs EDR

Antivirus (AV) mainly relies on **signatures**: it compares files against a database of known malware. It works well for known threats, but an attacker who uses new or disguised tooling can slip past it.

EDR keeps monitoring **after** something gets in, and judges activity by **behavior** rather than identity.

### Attack walkthrough: AV vs EDR

Attack chain:

`Phishing email → Word macro → PowerShell → Obfuscated payload download → Injection into svchost.exe → Remote access`

| Stage | Antivirus | EDR |
|---|---|---|
| Malicious document downloaded | No signature, so no alert | Logs and monitors the download |
| Document opened | `winword.exe` is legitimate, no alert | Records execution |
| Macro spawns PowerShell | No signature, no alert | **Flags the unusual parent-child relationship** (Word → PowerShell) |
| Obfuscated PowerShell | Usually not detected | **Flags the obfuscated command** |
| Injection into `svchost.exe` | Does not monitor memory injection | **Detects process injection** |
| Outbound connection from `svchost.exe` | No network visibility | **Flags unexpected outbound connection** |
| Outcome | May mark system as clean | Alert with the **full attack chain** and response options |

**Key takeaway:** AV asks *"Is this file known to be bad?"* EDR asks *"Is what this system is doing normal?"*

EDR also gives **organization-wide visibility**: if a suspicious file is found on one endpoint, it can be searched for across all others.

*Note:* EDR flagging an outbound connection is not network-level detection. It observes which process on that host is connecting, not the traffic of the whole network.

---

## 3. How EDR Works: Agents and Console

- **Agent (sensor):** a lightweight program installed on each endpoint. It monitors activity, streams data to the console in real time, and can perform basic signature and behavior detection on its own.
- **Console:** the central platform that receives data from all agents, correlates it, applies machine learning and threat intelligence, and generates alerts.

When an analyst clicks a response action (for example, isolate host), the console sends the command to the agent, which executes it on the endpoint.

### Alert handling workflow

1. **Acknowledge and prioritize** by severity: Critical, High, Medium, Low, Informational.
2. **Investigate** the details: executed files, processes, network connection attempts, registry changes.
3. **Classify** as a **true positive** (real threat) or **false positive** (benign activity wrongly flagged).
4. **Respond** from the console if it is a true positive.

### EDR in the wider ecosystem

EDR works alongside firewalls, DLP, email security gateways and IAM. These tools typically feed into a **SIEM**, which gives analysts one central place to investigate.

---

## 4. Telemetry

**Telemetry** is the data that agents collect and send to the console. It acts as the "black box" of an endpoint, holding what is needed for both detection and investigation.

Legitimate and malicious activity often look alike in isolation, so more context means better decisions. Attackers frequently use legitimate tools, and only the combined telemetry reveals what is really happening.

| Telemetry type | Examples of what it reveals |
|---|---|
| **Process** executions and terminations | Suspicious parent-child relationships, malware payloads |
| **Network** connections | C2 communication, unusual ports, data exfiltration, lateral movement |
| **Command line** activity | Malicious or obfuscated CMD / PowerShell commands |
| **File and folder** changes | Data staging, ransomware activity, dropped malicious files |
| **Registry** modifications | Persistence mechanisms and configuration tampering |

Telemetry also lets analysts find the **root cause**, follow the **full chain of events** and **reconstruct the attack timeline**.

---

## 5. Detection Techniques

| Technique | How it works | Example |
|---|---|---|
| **Behavioral detection** | Judges what a file or process does, not just what it is | `winword.exe` spawning `powershell.exe` |
| **Anomaly detection** | Learns a baseline of normal behavior and flags deviations (may cause false positives, but context helps analysts decide) | A process modifying an auto-start registry key unexpectedly |
| **IOC matching** | Compares activity against threat intelligence (hashes, IPs, domains). Less effective against zero-day attacks | A dropped executable whose hash matches a known attack |
| **MITRE ATT&CK mapping** | Labels alerts with the attack **tactic** (goal) and **technique** (method) | Scheduled task creation → Persistence / Scheduled Task/Job |
| **Machine learning** | Models trained on large datasets spot attack patterns where each step looks harmless alone | Fileless and multi-stage intrusions |

---

## 6. Response Actions

EDR supports **automated** responses (policies that block known malicious behavior) and **manual** responses by analysts.

| Action | Purpose | Notes |
|---|---|---|
| **Isolate host** | Cut the endpoint off from the network | Stops lateral movement; very effective for containment |
| **Terminate process** | Stop a malicious process only | Useful when a host is business-critical and cannot be isolated; avoid killing legitimate processes |
| **Quarantine file** | Move a malicious file to a location where it cannot execute | Can later be restored or permanently deleted |
| **Remote access** | Open a remote shell to run commands or scripts | CrowdStrike's version is called Real Time Response (RTR) |
| **Artefact collection** | Pull forensic evidence without physical access | Memory dumps, event logs, folder contents, registry hives |

---

## Key Takeaways

- EDR protects endpoints regardless of location, closing the gap left by perimeter-only security.
- Its three pillars are **visibility, detection and response**.
- Antivirus catches known threats; EDR catches suspicious **behavior**, including fileless and obfuscated attacks.
- **Agents** collect telemetry; the **console** correlates it and raises alerts.
- Detailed telemetry (process, network, command line, files, registry) enables both detection and investigation.
- Analysts triage by severity, decide between true and false positives, and respond directly from the console.
- EDR is host-based and works best as part of a larger stack feeding into a SIEM.

## Terms Covered

EDR, Endpoint, Agent/Sensor, Telemetry, Process Tree, Signature, Behavioral Detection, Anomaly Detection, IOC, MITRE ATT&CK, Macro, Obfuscation, Process Injection, C2, Data Exfiltration, Lateral Movement, Persistence, True/False Positive, Quarantine, RTR, SIEM

## References

- [TryHackMe: Introduction to EDR](https://tryhackme.com/) (search for the room)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

---

## Knowledge Check

Self-made questions to test understanding of the room. Click a question to reveal the answer.

### Section A: Concepts

<details>
<summary><b>Q1.</b> Why did remote work expose the limits of perimeter-based security?</summary>

Devices moved outside the organization's network, so firewalls and gateways no longer sat between them and the internet. The endpoint itself needs protection.
</details>

<details>
<summary><b>Q2.</b> Name the three pillars of EDR and give one capability of each.</summary>

Visibility (process tree, historical data), Detection (behavioral and ML-based), Response (isolate, terminate, quarantine).
</details>

<details>
<summary><b>Q3.</b> Why is EDR not considered a network-level detection tool, even though it can flag an outbound connection?</summary>

It only sees activity from the host it is installed on (which process connected where). It does not inspect traffic across the whole network. NDR and IDS/IPS do that.
</details>

<details>
<summary><b>Q4.</b> What is the main difference in how AV and EDR decide something is malicious?</summary>

AV mostly matches against known signatures. EDR evaluates behavior and context over time.
</details>

<details>
<summary><b>Q5.</b> What is the difference between an EDR agent and the EDR console?</summary>

The agent sits on the endpoint, collects telemetry and does basic detection. The console receives data from all agents, correlates it, applies ML and threat intelligence, and raises alerts.
</details>

### Section B: Scenario Based

<details>
<summary><b>Q6.</b> An alert shows <code>excel.exe</code> spawning <code>cmd.exe</code>, which launches an encoded PowerShell command. Which detection techniques are most relevant and why?</summary>

Behavioral detection (unusual parent-child chain) and command-line telemetry (encoded or obfuscated command). MITRE mapping would also label the stage, and ML may identify the chain as a whole.
</details>

<details>
<summary><b>Q7.</b> A legitimate <code>svchost.exe</code> suddenly makes an outbound connection to an unknown IP. Why might an AV miss this while an EDR catches it?</summary>

AV trusts the legitimate process and does not monitor memory injection or process behavior. EDR tracks process-level network activity and compares it to expected behavior, so the unusual connection (and possible injection) stands out.
</details>

<details>
<summary><b>Q8.</b> A critical database server shows a malicious process running. Isolating the host would stop the business. What do you do?</summary>

Terminate only the malicious process (carefully, to avoid killing a legitimate one), then investigate further, for example through remote access or artefact collection.
</details>

<details>
<summary><b>Q9.</b> A user reports a strange file but it has not run yet. Which response action fits best?</summary>

Quarantine the file so it cannot execute, then review it before restoring or deleting.
</details>

<details>
<summary><b>Q10.</b> An alert is triggered by an admin's legitimate maintenance script that changes an auto-start registry key. What kind of alert is this, and how do you confirm it?</summary>

Likely a false positive from anomaly detection. Confirm by reviewing the full alert context (user, parent process, timing) and verifying with the admin or change records.
</details>

### Section C: Telemetry and Detection

<details>
<summary><b>Q11.</b> List the five telemetry types covered and one threat each helps expose.</summary>

Process (suspicious parent-child), Network (C2 or exfiltration), Command line (obfuscated scripts), Files/folders (ransomware or data staging), Registry (persistence).
</details>

<details>
<summary><b>Q12.</b> Why does IOC matching struggle with zero-day attacks?</summary>

Zero-days are new, so no indicators have been published in threat intelligence feeds yet.
</details>

<details>
<summary><b>Q13.</b> What is the difference between a MITRE tactic and a technique? Give an example.</summary>

A tactic is the attacker's goal, a technique is the method. Example: Persistence (tactic) via Scheduled Task/Job (technique).
</details>

<details>
<summary><b>Q14.</b> Why is isolating a host effective against lateral movement?</summary>

Attacks often start on one machine and spread to others over the network. Cutting that machine off prevents further spread.
</details>

<details>
<summary><b>Q15.</b> Name four artefacts an analyst can collect remotely for forensics.</summary>

Memory dump, event logs, specific folder contents, registry hives.
</details>

---

*Writeup covers Tasks 2 to 6 of the room.*
