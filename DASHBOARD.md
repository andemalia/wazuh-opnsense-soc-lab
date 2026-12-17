# Dashboard build sheet

Use wazuh-alerts-* with timestamp as the time field. Set Last 24 hours and refresh every minute. Keep dashboard-wide search empty. Apply the queries below inside individual visualizations. The layout below is a suggested arrangement for the 12 built panels.

| Row | Panel | Configuration |
|---|---|---|
| 1 | Total Security Alerts | Metric, Count, all alerts |
| 1 | Critical Security Alerts | Metric, Count, rule.level >= 12 |
| 1 | Firewall Block Alerts | Metric, Count, firewall query |
| 1 | Suricata IDS Alerts | Metric, Count, IDS query |
| 2 | Security Alerts Over Time | Area, Count by Date Histogram on timestamp, Auto |
| 3 | Alert Severity Distribution | Donut, Count, Split slices by filters below |
| 3 | Top 10 Security Rules Triggered | Horizontal bar, Terms on rule.description |
| 4 | Blocked Source IPs | Horizontal bar, firewall query, Terms on data.srcip |
| 4 | Blocked Destination IPs | Horizontal bar, firewall query, Terms on data.dstip |
| 5 | Blocked Destination Ports | Horizontal bar, firewall query, Terms on data.dstport |
| 5 | Security Alerts by Agent | Vertical bar, Terms on agent.name |
| 6 | Recent High and Critical Alerts | Discover saved search, rule.level >= 8, newest first |

For Terms select Count descending and size 10. A description can be shared by rules or vary with event details. Use rule.id when the question requires distinct rule IDs.

### Firewall query

```text
agent.id:"011" AND decoder.name:"pf" AND data.action:"block"
```

### IDS query

```text
agent.id:"011" AND rule.groups:"suricata"
```

Replace 011 with the enrolled firewall ID in another lab. Inspect active filter chips after clicking bars. A port-specific chip once hid every destination except 443.

### Custom severity bands

| Label | DQL | Color |
|---|---|---|
| Low | rule.level >= 0 AND rule.level <= 4 | Green |
| Medium | rule.level >= 5 AND rule.level <= 7 | Yellow |
| High | rule.level >= 8 AND rule.level <= 11 | Orange |
| Critical | rule.level >= 12 AND rule.level <= 15 | Red |

![Three visible severity slices and four legend entries](images/severity.webp)

The labels are local dashboard conventions. The critical metric uses a separate count scale. Zero is green, one through four are yellow and five or more are red within the configured range.

### Investigation table

In Discover keep Time and add agent.name, rule.level, rule.id, rule.description, data.srcip, data.dstip, data.dstport and data.action. Save the search and add it as a full-width panel. Use agent.name to identify the reporter. manager.name identifies the processor.

For Suricata inspect data.src_ip, data.dest_ip and data.alert.action in the expanded event. Blank firewall columns can reflect a different decoder. The table includes all qualifying agents.

### Cross-check

Use the same fixed time window for comparisons. Compare the firewall metric with Discover using the firewall query. Inspect missing fields or terms outside the top ten before assuming missing events. Reopen the dashboard to check layout and refresh persistence. A URL-state warning cleared after a hard reload during this exercise.
