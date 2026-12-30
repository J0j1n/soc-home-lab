# Evidence register

These screenshots are point-in-time views from controlled lab exercises, not raw event exports or evidence of a real incident. See the [investigation report](investigation-report.md) for findings and limitations.

## Investigation evidence

| ID | Artifact | What it shows |
| --- | --- | --- |
| E01 | [SOC-001 report](screenshots/soc-001-system-discovery.png) | Sysmon discovery report and grouped command results. |
| E02 | [SOC-002 search](screenshots/soc-002-encoded-powershell.png) | Encoded PowerShell extraction and matching process context. |
| E03 | [SOC-003 search](screenshots/soc-003-brute-force-search.png) | Event 4625 threshold search with six lab failures. |
| E04 | [SOC-004 correlation](screenshots/soc-004-login-correlation.png) | A success after failures for the lab test account. |
| E05 | [Group membership](screenshots/soc-005-group-membership.png), [account/group correlation](screenshots/soc-005-account-group-correlation.png) | Test-group addition and new account added to a local group. |
| E06 | [Task action](screenshots/soc-006-task-action.png), [lifecycle](screenshots/soc-006-task-lifecycle.png) | Lab task start/action and creation/deletion events. |
| E07 | [Registry validation](screenshots/soc-007-registry-validation.png), [process correlation](screenshots/soc-007-registry-process-correlation.png) | Run-key activity and correlation search. |
| E08 | [Network events](screenshots/soc-008-network-events.png), [repeated connections](screenshots/soc-008-repeated-network-connections.png) | Connection records and timing summary. |
| E09 | [DNS events](screenshots/soc-009-dns-events.png), [process/DNS correlation](screenshots/soc-009-process-dns-correlation.png) | Lab DNS records and process correlation; dashboard panel is test-domain scoped. |

Additional context: [SOC-001 discovery search](screenshots/soc-001-discovery-search.png), [SOC-002 indicators](screenshots/soc-002-powershell-indicators.png), [SOC-003 failed events](screenshots/soc-003-failed-login-events.png), and [SOC-004 login timeline](screenshots/soc-004-login-timeline.png). The [gallery](soc-task-gallery.md) shows all task images together.

## Dashboard evidence (SOC-010)

The following captures document a dashboard under construction, not a fully validated monitoring system. Each is a snapshot; time filters and end-to-end behavior remain unverified.

**Overview:** [KPI cards](screenshots/dashboard-kpis.png) and [Windows Security distribution](screenshots/dashboard-distribution.png).

**Detection panels:** [Security and discovery](screenshots/security-and-discovery.png); [PowerShell and brute force](screenshots/powershell-and-brute-force.png); [login correlations](screenshots/login-correlations.png).

**Further panels:** [Account and task persistence](screenshots/account-and-task-persistence.png); [registry and network](screenshots/registry-and-network.png); [network and test DNS](screenshots/network-and-test-dns.png). SOC-009 is scoped to a test domain.

**Telemetry:** [Endpoint health](screenshots/telemetry-health.png) and [ingestion delay](screenshots/ingestion-delay.png). The latter shows anomalous positive and negative values; timestamps require investigation.
