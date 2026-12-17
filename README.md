# Home SOC | Wazuh, OPNsense and Suricata

I built a 12-panel dashboard to answer three questions about my home network. Which systems are generating alerts? What traffic did the firewall block? Which events need a closer look?

The most useful test came after an enrollment failure. I traced a rejected agent ID to a key file the Wazuh service account could not read. After restoring group read access, I followed a controlled Suricata alert from the WAN interface through the agent to a searchable Wazuh event.

**Lab snapshot · December 16–17, 2026**  
One dashboard refresh showed 270 alerts, including four firewall block alerts and one Suricata test alert. Zero alerts met my critical threshold. These counts overlap and change with the rolling 24-hour window.

![Alert volume over time with a peak close to 18:00](images/timeline.webp)

## Architecture

```mermaid
flowchart TB
  WAN[Internet] <-->|WAN| FW[OPNsense firewall]
  FW <-->|LAN| LAN[Home devices]
  FW -->|WAN packet capture| IDS[Suricata in IDS mode]
  IDS -->|eve.json| AG[Wazuh agent on OPNsense]
  FW -->|filterlog via local syslog file| AG
  AG -->|Collected events| M[Wazuh manager]
  D[Local disk usage check] -->|Every 6 minutes| M
  M -->|Alerts via Filebeat| I[Wazuh indexer]
  I -->|Search results| UI[Wazuh dashboard]
  UI -->|Agent status via API| M
```

The diagram shows the logical event path. The Wazuh components share a virtual appliance. Suricata observed traffic in passive mode. The firewall made the block decisions.

## What the data showed

The three most common descriptions involved PAM session changes and successful privileged commands. Administrative work was a plausible explanation. Confirming the cause would require correlating each alert with the account, command and maintenance window.

![Horizontal ranking of the ten most frequent alert descriptions](images/rules.webp)

## Explore the project

- [Implementation and recovery](OPERATIONS.md) covers enrollment, service checks and disk monitoring.
- [Dashboard build sheet](DASHBOARD.md) lists all 12 panels, queries and field names.
- [Validation record](EVIDENCE.md) traces the IDS test, firewall investigation and disk simulations.

This is a documented home lab. The screenshots come from separate refreshes. I selected views without network addresses or browser account details and omitted raw logs, credentials and agent keys.
