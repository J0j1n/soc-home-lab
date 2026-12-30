# SOC Home Lab: Security Monitoring and Detection

A virtual SOC lab for practicing endpoint telemetry collection, SPL searches, investigation and triage. The activity shown was generated in a controlled lab, not presented as evidence of a real intrusion.

**[SOC-001 through SOC-010 screenshot gallery](soc-task-gallery.md)**

## Repository guide

[Investigation report](investigation-report.md) | [Evidence register](evidence.md) | [Screenshots](screenshots/)

## Objectives and workflow

The lab practices collecting endpoint telemetry, searching and correlating events with SPL, reviewing suspicious behavior and documenting evidence. Searches and dashboard panels support manual investigation; they are not a production detection program.

## Architecture

Windows 11 endpoint (Security logs and Sysmon) -> Splunk Universal Forwarder -> Ubuntu Server with Splunk Enterprise 10.4.3 -> SPL searches, saved reports and Dashboard Studio.

The VMs run in Oracle VirtualBox. Kali Linux is available for testing; most simulations were performed on the Windows endpoint.

## Telemetry and investigations

Windows Security events support login, account and task investigations; Sysmon provides process, network, registry and DNS telemetry.

The following summarizes the observed lab results. See the [investigation report](investigation-report.md) for steps and triage, and the [evidence register](evidence.md) for individual captures.

| Task and screenshots | Observed result |
| --- | --- |
| [SOC-001: System discovery](soc-task-gallery.md#soc-001-system-discovery) | Saved report first row: nine executions, seven unique commands. |
| [SOC-002: PowerShell](soc-task-gallery.md#soc-002-suspicious-powershell) | Encoded payload extracted with process context; encoding alone does not prove intent. |
| [SOC-003: Failed logons](soc-task-gallery.md#soc-003-brute-force-login) | Six failures from a loopback source in the captured result. |
| [SOC-004: Login correlation](soc-task-gallery.md#soc-004-login-correlation) | Six failures followed by a lab success from loopback; not proof of unauthorized access. |
| [SOC-005: Account and group changes](soc-task-gallery.md#soc-005-account-and-group-changes) | Test-group addition and new account added to local Users; review actor and authorization. |
| [SOC-006: Scheduled task](soc-task-gallery.md#soc-006-scheduled-task-persistence) | Lab task and action started; creation and deletion recorded. |
| [SOC-007: Registry persistence](soc-task-gallery.md#soc-007-registry-persistence) | Run-key set and delete activity captured; process correlation searched. |
| [SOC-008: Network connections](soc-task-gallery.md#soc-008-network-connections) | Network events and repeated connections with timing captured; repetition alone is not proof of command and control. |
| [SOC-009: DNS correlation](soc-task-gallery.md#soc-009-dns-and-process-correlation) | DNS and process correlation captured for lab test domains; broader detection remains unvalidated. |
| [SOC-010: Monitoring dashboard](soc-task-gallery.md#soc-010-centralized-soc-monitoring-dashboard) | Saved as work in progress; SOC-001–003 returned results in All time, with validation and panels still outstanding. |

## Dashboard and limitations

SOC-010 is a work-in-progress Dashboard Studio view with KPI, distribution, report-backed investigation and telemetry panels.

Validation and time filters remain incomplete. The SOC-009 panel is test-domain scoped; the ingestion-delay view shows a timestamp anomaly.

The Splunk Free license does not provide scheduled alerting. The queue and severity distribution are not yet built.

## Next steps

Validate each report and time filter, investigate the timestamp anomaly, reconcile the SOC-009 test-domain scope, and develop the investigation queue and severity distribution.

## Screenshots

**SOC-001: System discovery report**

![SOC-001 saved report](screenshots/soc-001-system-discovery.png)

**SOC-010: Dashboard overview**

![SOC dashboard KPIs](screenshots/dashboard-kpis.png)

![PowerShell and brute-force panels](screenshots/powershell-and-brute-force.png)

[Browse all dashboard screenshots](screenshots/)

**SOC-002: Encoded PowerShell search**

![SOC-002 encoded PowerShell search](screenshots/soc-002-encoded-powershell.png)

**SOC-003: Brute-force login search**

![SOC-003 brute-force search and result](screenshots/soc-003-brute-force-search.png)

**SOC-004: Login after failures**

![SOC-004 failure-to-success correlation](screenshots/soc-004-login-correlation.png)
