# SOC Home Lab: Investigation Report

## Executive summary

This report documents selected searches from a controlled Windows lab. Results demonstrate telemetry collection and triage, not a real intrusion or confirmed compromise. Screenshots are point-in-time evidence; these examples are not necessarily one attack sequence.

The lab uses Windows 11 Security logs and Sysmon, Splunk Universal Forwarder and Splunk Enterprise 10.4.3 on Ubuntu in VirtualBox. See the [project overview](README.md) for scope and dashboard status.

## SOC-001: Suspicious system discovery

The saved report detects three or more distinct discovery executables within a five-minute bucket using Sysmon Event ID 1 and maps the behavior to ATT&CK Discovery (TA0007). Its first row shows nine executions and seven unique commands. [View the report](screenshots/soc-001-system-discovery.png).

Legitimate administration can produce similar activity. Review user, parent process, command lines and surrounding events before classification.

## SOC-002: Encoded PowerShell

A Sysmon process search extracts an encoded PowerShell payload and returns a matching row with host, user and parent image context. [View the search](screenshots/soc-002-encoded-powershell.png). The dashboard's saved report output is narrower and shows the payload field.

Encoding alone does not establish malicious intent. Inspect the process tree and decoded content safely, then correlate other telemetry. The screenshot does not establish the payload's effect.

## SOC-003: Repeated failed logons

The captured Windows Security Event ID 4625 search groups failures in five-minute buckets by host and target user, retaining groups with at least five failures. The displayed result has six attempts and a loopback source. [View the search](screenshots/soc-003-brute-force-search.png).

Repeated failures are a lead, not proof of an attacker. Check logon type, source, account context and subsequent authentication. ATT&CK Brute Force (T1110) is relevant behavior to consider, not a confirmed attribution.

## SOC-004: Failures followed by success

The captured search correlates Security Event IDs 4625 and 4624 in a five-minute window, requiring at least five failures before a success. It is filtered to the lab test account and interactive logon type. The result shows six failures and a loopback source. [View the correlation](screenshots/soc-004-login-correlation.png).

The query labels this result High, but a lab success after failures does not prove unauthorized access. Confirm raw event order, identity and source and investigate subsequent activity; the label is not a production severity assessment.

## SOC-001–004: Investigation workflow

The screenshots show these steps: search Sysmon process creation for grouped discovery commands (001); extract encoded PowerShell and review process context (002); group Security 4625 failures by host, user and five-minute window (003); correlate 4625 failures with 4624 success for the lab account (004). Results and triage cautions are above. [Evidence gallery](soc-task-gallery.md).

## SOC-005: Account and group changes

**Steps:** Search Security Event 4732 for membership changes, extract actor, member and group, then correlate account creation (4720) with a membership event by account SID. **Result:** The captures show one test-group addition and a new account added to the local Users group; the query labels these Medium. Review the actor, group and authorization before treating a change as suspicious. [Screenshots](soc-task-gallery.md#soc-005-account-and-group-changes).

## SOC-006: Scheduled task persistence

**Steps:** Search Task Scheduler operational events for task and action execution, then search Security events for the task's lifecycle and actor. **Result:** The lab task shows task started and action started (notepad.exe), and Security events show creation and deletion. Investigate the task definition, command and owner before classifying persistence. [Screenshots](soc-task-gallery.md#soc-006-scheduled-task-persistence).

## SOC-007: Registry persistence

**Steps:** Search Sysmon registry events for the lab Run-key activity, inspect event type, image and target, then correlate registry activity with process creation. **Result:** The validation capture shows set and delete activity; a separate capture shows the process/registry correlation search. A Run-key change is a lead, not proof of malicious persistence; review the value, process and context. [Screenshots](soc-task-gallery.md#soc-007-registry-persistence).

## SOC-008: Network connections

**Steps:** Search Sysmon network connection events, extract process, source, destination and port, then group repeated connections and examine their timing. **Result:** The captures show network event records and a repeated-connection result with timing and a query-assigned severity. Repetition alone is not proof of command and control; compare the process and destination with expected lab activity. [Screenshots](soc-task-gallery.md#soc-008-network-connections).

## SOC-009: DNS and process correlation

**Steps:** Search Sysmon DNS events and correlate them with process creation using process identity, then review query names and process context. **Result:** The captures show DNS records and a process/DNS correlation result for lab test domains. The dashboard uses a test-domain-scoped report, not a general risk-scoring detection; broader coverage and validation remain open. [Screenshots](soc-task-gallery.md#soc-009-dns-and-process-correlation).

## SOC-010: Centralized SOC monitoring dashboard

**Steps:** Build KPI, timeline and event-distribution views in Splunk; add saved-report panels for SOC-001–008 and the test DNS correlation for 009; add telemetry health and ingestion-delay views. **Result:** The dashboard was saved with these panels. SOC-001–003 returned results in All time; the remaining panels and end-to-end behavior are not all validated. [Dashboard screenshots](soc-task-gallery.md#soc-010-centralized-soc-monitoring-dashboard).

## Disposition and next steps

These are controlled exercises, not a confirmed intrusion. SOC-010 remains in progress: the investigation queue and severity distribution are unbuilt, time filters and end-to-end behavior are unverified, and large positive and negative ingestion delays require timestamp and time-zone investigation. Splunk Free has no scheduled alerting here. Validate raw events and each report, normalize fields, verify forwarding and filters, and document false positives before operational use.
