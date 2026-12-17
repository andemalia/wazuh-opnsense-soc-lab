# Validation record

## Live test · Suricata to Wazuh

I created a temporary alert-only signature named LAB - Suricata Wazuh Detection Test. An ICMP echo request on WAN produced the signature in OPNsense. The matching Wazuh record showed event_type alert, action allowed, decoder json and rule 86601 at level 3. The signature and timestamps tied the two records together.

| Observation | Time |
|---|---|
| Suricata event | Dec 16, 2026 18:54:08.343942 CST |
| Wazuh alert | Dec 17, 2026 00:54:08.745 UTC |

The timestamps differ by about 0.40 seconds after conversion. Clock alignment was not independently measured. This single observation cannot establish ingestion latency. Threat Hunting returned one match for the agent and rule. I disabled the test signature afterward.

![One matching Suricata group alert for the firewall agent](images/ids.webp)

The screenshot uses the broader Suricata group query. It corroborates the count. The rule and action above came from the manager record.

## Firewall investigation

At one refresh the firewall counter showed four alerts. The port chart showed three for 443 and one for 48045. The separate high-priority table showed three level-10 alerts, all rule 87702. The two views use different filters. The fourth record would need inspection before assigning it a severity.

One internal source matched a Roku Premiere in the DHCP lease and neighbor views. The source had a dynamic lease, so historical attribution requires a lease covering the event time. One Dec 16 alert contained older Dec 13 firewall lines. For timeline analysis compare original packet times with alert creation times.

Rule 87702 combined repeated blocks. The chart counts alert documents, and a correlated document may contain several packet records with different destinations. The pfSense wording belongs to the matched rule. The reporting firewall was OPNsense. A brute-force tag alone cannot confirm attempted logins.

## Simulated disk checks

| Intended root usage | Sample | Rule | Level | Observed outcome |
|---|---|---|---|---|
| 75–84% | 75% | 100501 | 5 | Warning |
| 85–94% | 90% | 100502 | 9 | High |
| 95–99% | 97% | 100503 | 12 | Critical |
| 100% | 100% | 100504 | 14 | Emergency |

The configuration test passed and the collector logged its six-minute schedule. Only the listed samples are documented here. Delivery by email was skipped. A mail flag in logtest does not confirm delivery.

## Remaining checks

- Verify the saved layout and one-minute refresh after reopening the dashboard.
- Compare both sides of each disk threshold with synthetic inputs and include a non-root mount as a negative control.
- Check the next scheduled IDS update and confirm the last successful download time.
- Review the unexplained external source against firewall state and original logs before classifying it.
