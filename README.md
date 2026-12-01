# Building a SOC + Honeynet in Azure (Live Traffic)

![Azure SOC honeynet overview](https://github.com/user-attachments/assets/3bdae00c-e96d-4244-b42f-65a5330584c0)

I deployed a small honeynet in Microsoft Azure, exposed it to the internet, and routed every log source into a Log Analytics workspace so Microsoft Sentinel could build attack maps, raise alerts, and open incidents. I measured the environment for 24 hours while it was wide open, hardened it, then measured another 24 hours.

**Result:** after hardening, Sentinel incidents went from 271 to 0, malicious inbound flows from 490 to 0, and Linux syslog volume from 10,345 events to 23.

## Stack

| Layer | Components |
| --- | --- |
| Compute | 2 Windows VMs, 1 Linux VM |
| Network | Virtual Network, Network Security Groups, Private Endpoints |
| Data | Azure Storage Account, Azure Key Vault, MSSQL |
| Logging | Log Analytics Workspace: Windows Security Events, Linux Syslog, NSG flow logs |
| Detection / response | Microsoft Sentinel (attack-map workbooks, alerts, incidents), Microsoft Defender for Cloud |

## How the data flows

```mermaid
flowchart LR
    Internet((Internet attackers)) -->|RDP / SMB / SSH / MSSQL| NSG[Network Security Group]
    NSG --> WinVM[Windows VMs]
    NSG --> LinuxVM[Linux VM]
    Internet -.->|public endpoints<br/>before hardening| KV[Key Vault]
    Internet -.-> SA[Storage Account]

    WinVM -->|SecurityEvent| LAW[(Log Analytics Workspace)]
    LinuxVM -->|Syslog| LAW
    NSG -->|Flow logs| LAW
    KV -->|Diagnostic logs| LAW
    SA -->|Diagnostic logs| LAW
    MDC[Defender for Cloud] -->|SecurityAlert| LAW

    LAW --> Sentinel[Microsoft Sentinel]
    Sentinel --> Maps[Attack map workbooks]
    Sentinel --> Incidents[Incidents]
```

## Architecture before hardening

![Architecture before hardening](https://github.com/user-attachments/assets/5854a52d-be09-42b1-a4db-ac35f1a6d641)

Everything was deliberately exposed. NSGs allowed all inbound traffic, the VMs' built-in firewalls were off, and Key Vault and Storage had public endpoints with no Private Endpoints in front of them.

## Architecture after hardening

![Architecture after hardening](https://github.com/user-attachments/assets/6ad56273-b8aa-45d3-8b54-2b57025ed998)

- NSGs block all inbound traffic except from a single admin workstation.
- Host firewalls are re-enabled on every VM.
- Key Vault and Storage are reachable only through Private Endpoints.

## Attack maps before hardening

![NSG allowed inbound malicious flows](https://github.com/user-attachments/assets/42116407-051d-4bf9-a61e-d23d97266278)
![Linux Syslog auth failures](https://github.com/user-attachments/assets/d3c03b6f-5b3e-48f7-abc3-31b17febeae4)
![Windows RDP/SMB auth failures](https://github.com/user-attachments/assets/57c45470-513e-48dc-a3ac-e1508ba13268)
![MSSQL auth failures](https://github.com/user-attachments/assets/9a8fbce9-21ac-4085-adc1-4e99b77bc933)

## Attack maps after hardening

Every map query returned zero results for the 24 hours after hardening, so there are no maps to show.

## Metrics

- Before hardening: `2024-08-01 17:59:36` to `2024-08-02 17:59:36`
- After hardening: `2024-08-20 19:02:04` to `2024-08-21 19:02:04`

| Table | What it measures | Before | After | Change |
| --- | --- | ---: | ---: | ---: |
| `SecurityEvent` | Windows event logs | 82,508 | 8,976 | −89.12% |
| `Syslog` | Linux event logs | 10,345 | 23 | −99.78% |
| `SecurityAlert` | Defender for Cloud alerts | 4 | 0 | −100% |
| `SecurityIncident` | Sentinel incidents | 271 | 0 | −100% |
| `AzureNetworkAnalytics_CL` | Malicious inbound flows allowed by NSGs | 490 | 0 | −100% |

## Reproduce it

The [`queries/`](queries/) folder holds the KQL behind the numbers and maps above:

| Query | What it produces |
| --- | --- |
| [`metrics.kql`](queries/metrics.kql) | The five before/after counts in the metrics table, for any 24-hour window |
| [`map-windows-rdp-smb-auth-failures.kql`](queries/map-windows-rdp-smb-auth-failures.kql) | Failed Windows logons (EventID 4625) by source IP and location |
| [`map-linux-ssh-auth-failures.kql`](queries/map-linux-ssh-auth-failures.kql) | Failed SSH logins from `auth`/`authpriv` syslog |
| [`map-mssql-auth-failures.kql`](queries/map-mssql-auth-failures.kql) | SQL Server login failures (EventID 18456) from the Application log |
| [`map-nsg-malicious-flows.kql`](queries/map-nsg-malicious-flows.kql) | Inbound flows from known-malicious IPs that the NSG allowed |

Locations come from the built-in [`geo_info_from_ip_address()`](https://learn.microsoft.com/kusto/query/geo-info-from-ip-address-function) function, so no GeoIP watchlist upload is needed. To turn a query into a map, paste it into a Sentinel workbook, choose the **Map** visualization, and set latitude/longitude to the `Latitude`/`Longitude` columns.

> **If you build this lab today:** Azure has retired NSG flow logs, so `AzureNetworkAnalytics_CL` no longer fills up. Enable virtual network flow logs with Traffic Analytics and use the `NTANetAnalytics` version at the bottom of `map-nsg-malicious-flows.kql`. The lab environment has been torn down, so these queries are written against Microsoft's documented table schemas and need a live workspace to run.

## Takeaways

- The attack maps show the exposed VMs drew authentication failures on RDP/SMB, SSH and MSSQL. Closing the NSGs and moving PaaS resources behind Private Endpoints removed that traffic entirely.
- Windows `SecurityEvent` volume fell but didn't reach zero, since the VMs keep logging their own activity.
- The "after" window had no real users on it. A production environment would still generate alerts, which is why tuned analytics rules and continuous monitoring matter as much as a locked-down perimeter.

## Security

How this project is secured, its known limits, and how to report a vulnerability privately: [SECURITY.md](SECURITY.md).
