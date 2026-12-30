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

## Disposition and next steps

These are controlled exercises; no real-world impact, containment or eradication is asserted. The other cases are listed in the README, but detailed narratives and validation are not supplied by these four screenshots.

The dashboard is in progress: SOC-009 is test-domain scoped, filters and end-to-end behavior remain unverified, and large positive and negative ingestion delays require timestamp investigation. Splunk Free has no scheduled alerting here.

Validate timestamps and time zones against raw endpoint logs; verify forwarding and filters; normalize report fields before building an investigation queue and severity distribution; test each case end-to-end. Document false positives and scope before operational use.
