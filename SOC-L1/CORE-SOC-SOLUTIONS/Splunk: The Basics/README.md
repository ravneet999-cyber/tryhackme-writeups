# TryHackMe: Splunk Basics Writeup

> **Category:** SIEM / SOC | **Difficulty:** Easy | **Platform:** TryHackMe

**03:12 AM.** An alert fires: someone logged into the VPN from the wrong country. You open the log file and see thousands of lines of raw JSON. You could scroll. You could squint. Or you could ask a question and get the answer in two seconds.

That is what Splunk is for. In this room I learned how Splunk is built, how to find my way around it, how to get data into it, and how to interrogate VPN logs the way a SOC analyst would.

Related: [Linux 2](../../Operating-System/Linux/Linux-2/README.md)

![Splunk architecture](splunk-architecture.png)

---

## Table of Contents

1. [TL;DR](#tldr)
2. [Task 1: Splunk components](#task-1-splunk-components)
3. [Task 2: The home screen](#task-2-the-home-screen)
4. [Task 3: Ingesting the VPN logs](#task-3-ingesting-the-vpn-logs)
5. [Task 4: Interrogating the data with SPL](#task-4-interrogating-the-data-with-spl)
6. [Mistakes to avoid](#mistakes-to-avoid)
7. [Key takeaways](#key-takeaways)
8. [Where to go next](#where-to-go-next)

---

## TL;DR

| Topic | What I learned |
|---|---|
| Components | **Forwarder** collects, **Indexer** stores, **Search Head** lets me search |
| Interface | Splunk Bar, Apps Panel, Explore Splunk, Home Dashboard |
| Ingestion | Add Data, then a 5-step wizard (Source, Source Type, Input Settings, Review, Done) |
| Searching | **SPL**: pick an index, then pipe (`\|`) through filters and `stats` |
| The practical | Upload `VPN_logs` into index `vpn_logs` and answer 5 questions |

---

## Task 1: Splunk components

Splunk is a **SIEM**. It collects, analyses and correlates network and machine logs in real time so that threats stand out instead of hiding in noise.

Three components work as one pipeline:

```mermaid
sequenceDiagram
    autonumber
    participant S as Log source
    participant F as Forwarder
    participant I as Indexer
    participant H as Search Head
    actor A as Analyst
    S->>F: generates logs
    F->>I: ships the data
    I->>I: parses and stores events
    A->>H: writes an SPL search
    H->>I: sends the search request
    I-->>H: returns matching events
    H-->>A: table or chart with the answer
```

*From a log line being written to an answer on my screen.*

| Component | Job |
|---|---|
| **Forwarder** | Lightweight agent on the endpoint. Collects logs and ships them to Splunk. Small CPU and memory footprint. |
| **Indexer** | Processes incoming data and stores it as searchable events. Some fields are indexed on arrival, many more are extracted when I run a search. |
| **Search Head** | Where I work. In the Search & Reporting app I write SPL, and results come back as field-value pairs, tables and charts (pie, bar, column). |

Typical sources: web servers, Windows Event Logs, PowerShell and Sysmon, Linux host logs, database logs.

**Q: Which component is used to collect and send data over the Splunk instance?**
→ `Forwarder` (Splunk Forwarder)

---

## Task 2: The home screen

Four zones. Learn them once and Splunk never feels confusing again.

| Zone | What it is |
|---|---|
| **Splunk Bar** | Top strip: Messages, Settings, Activity (watch search jobs), Help, Find. Also lets me switch apps. |
| **Apps Panel** | Installed apps. The default in every install is **Search & Reporting**. |
| **Explore Splunk** | Quick links: **Add Data**, add apps, open the docs. |
| **Home Dashboard** | Empty by default. Pick one from the dropdown, or build my own and find it under the **Yours** tab. |

![Splunk home screen mapped](splunk-home-screen.png)

**Q: In the Add Data tab, which option is used to collect data from files and ports?**
→ `Monitor`

(`Upload` is the option for a file on my own machine, which is what I use in the next task.)

---

## Task 3: Ingesting the VPN logs

Splunk can ingest almost anything: event logs, website logs, firewall logs and more. Here I load a VPN log file (`VPN_logs`) using **Add Data → Upload**.

The wizard has five steps:

1. **Select Source**: choose the log file
2. **Select Source Type**: what kind of data it is (JSON, syslog...)
3. **Input Settings**: the index and hostname
4. **Review**: check everything
5. **Done**: data is ready to analyse

![Upload wizard](upload-wizard.png)

**My import settings**

```text
Source type : JSON (keep what Splunk detects)
Index       : create a new empty index called  vpn_logs
Time picker : All time (set this before searching!)
```

The file is newline-delimited JSON: one event per line. If the field names do not show up in results, I add `| spath` after the base search so Splunk parses the JSON.

> **Warning:** upload the file only **once**. Uploading again to the same index counts every event twice. If I need a redo, I use a new empty index and swap its name into the searches.

---

## Task 4: Interrogating the data with SPL

SPL reads like a pipeline: start with a data set, then pipe it through filters and calculations.

![Anatomy of an SPL search](spl-anatomy.png)

**Sanity check: how many events did I load?**

```splunk
index=vpn_logs
| stats count
```

**How many events belong to the user Maleena?**

```splunk
index=vpn_logs
| spath
| search UserName="Maleena"
| stats count
```

**Which username is behind the IP 107.14.182.38?**

```splunk
index=vpn_logs
| spath
| search Source_ip="107.14.182.38"
| stats values(UserName) as UserName count
```

**How many events came from every country except France?**

```splunk
index=vpn_logs
| spath
| search Source_Country!="France"
| stats count
```

**How many VPN events involve the IP 107.3.206.58?**

```splunk
index=vpn_logs
| spath
| search Source_ip="107.3.206.58"
| stats count
```

### Thinking like an analyst

The five questions are really one workflow: spot a clue, pivot on it, scope the activity, decide.

![Analyst pivot](analyst-pivot.png)

### Answers

| Question | Answer |
|---|---|
| Events in the log file | `<fill in from your search>` |
| Events by user Maleena | `<fill in from your search>` |
| Username for IP 107.14.182.38 | `<fill in from your search>` |
| Events from all countries except France | `<fill in from your search>` |
| Events for IP 107.3.206.58 | `<fill in from your search>` |

### What each piece does

| Piece | Meaning |
|---|---|
| `index=vpn_logs` | Which bucket of data to search |
| `\| spath` | Parse the JSON so fields become searchable |
| `\| search field="x"` | Keep only matching events |
| `!=` | Exclude a value |
| `\| stats count` | Count what is left |
| `\| stats values(f)` | List the distinct values of a field |

---

## Mistakes to avoid

When my search shows the wrong thing, I walk through this:

```mermaid
flowchart TD
    A[Search returns nothing<br/>or the wrong count] --> B{Is the time picker<br/>on All time?}
    B -- No --> B1[Set it to All time]
    B -- Yes --> C{Is the index name<br/>exactly vpn_logs?}
    C -- No --> C1[Fix the typo]
    C -- Yes --> D{Do field searches<br/>return nothing?}
    D -- Yes --> D1[Add pipe spath<br/>after the base search]
    D -- No --> E{Is the count<br/>exactly double?}
    E -- Yes --> E1[File was uploaded twice.<br/>Use a new empty index]
    E -- No --> F[Recheck the field value<br/>and its spelling]
```

The same four problems in words:

1. **Searching before setting the time picker.** If the range is too narrow I get zero or partial results. Use **All time** for this room.
2. **Uploading twice.** Doubled events mean every count is wrong.
3. **Forgetting `| spath`.** If my field searches return nothing, this is the first thing to try.
4. **Typos in the index name.** `vpn_log` is not `vpn_logs`.

---

## Key takeaways

1. **Forwarder, Indexer, Search Head.** Collect, store, search. Easy to remember, and the core of Splunk's design.
2. **Filter first, count second.** Narrow by user, IP or country, then use `stats`.
3. **Pivot on one clue.** One suspicious IP gives a username, and a username gives its whole activity trail.
4. **Verify the import** before blaming the data. Index, time range and duplicates cause most wrong answers.
5. **This is real SOC work in miniature.** A foreign country, a repeated IP and an unusually busy user are exactly the clues real alerts are built on.

---

## Where to go next

- Splunk: Exploring SPL
- Incident Handling with Splunk
- Investigating With Splunk
- Benign (challenge)
- PoshEclipse (challenge)

---

*Part of my [TryHackMe writeups](../../README.md).*
