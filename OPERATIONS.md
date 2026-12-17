# Implementation and recovery

## Environment

The all-in-one Wazuh appliance ran on Proxmox. The captured manager and API version was 4.14.8. OPNsense reported FreeBSD 15.1-RELEASE-p8 and agent 4.14.11. This records the observed environment. Before rebuilding, check version compatibility and choose a supported pairing. The agent reported a newer patch than the manager.

## Follow the event path

1. Check manager and dashboard service state. Open the dashboard's Server APIs page and verify that the manager connection is online. After rotating the API administrator credential I also verified an authenticated HTTP 200 response. Keep API and dashboard service credentials separate.
2. Configure the OPNsense agent with the manager address and enroll it under a unique name. Confirm the new ID in the manager inventory. The enrolled name can differ from the firewall hostname.
3. Verify that the agent reads firewall syslog and Suricata JSON. In this lab the alert locations were /var/ossec/logs/opnsense_syslog.log and /var/log/suricata/eve.json. Confirm actual paths on the firewall before adapting them.
4. In OPNsense I enabled PCAP live IDS on WAN, downloaded Emerging Threats rules and checked individual enabled flags. The interface listed 35,356 signatures, including disabled entries. I scheduled daily rule updates and reloads at midnight. The schedule was visible. A subsequent successful run was not captured.
5. Generate a controlled local test alert and check each stage described in [the evidence log](EVIDENCE.md). Disable the temporary test rule afterward. Leave the regular IDS rules enabled.

## Incident record · Enrollment succeeded but events failed

**Symptom.** The enrollment service rejected a duplicate name for agent 010. The manager database showed never_connected and no keepalive. After the stale enrollment was removed, the firewall received ID 011. The receiver then logged Invalid ID 011 every few seconds.

**Investigation.** I compared the registration list, live inventory and manager logs. A database row and a generated key established registration. Neither established that the receiver could read the key. I backed up the file before making changes. No database edits were needed.

Read-only checks on the manager, with the historical ID shown as an example

```sh
sudo systemctl is-active wazuh-manager wazuh-dashboard
sudo /var/ossec/bin/manage_agents -l
sudo /var/ossec/bin/agent_control -l
sudo grep -E 'wazuh-authd|wazuh-remoted' /var/ossec/logs/ossec.log | tail -20
sudo stat -c '%U %G %a' /var/ossec/etc/client.keys
sudo -u wazuh test -r /var/ossec/etc/client.keys && echo READABLE || echo UNREADABLE
```

**Resolution.** On this appliance the owner and group were root and wazuh. Mode 0600 left the group without read access. After I changed the mode to 0640, the service account read check passed and the agent progressed from Pending to Active. I verified incoming events in alerts.json. This was a case-specific correction. Check local ownership, service identity and package defaults before changing permissions. Never publish client.keys or its backup.

**If it recurs.** Check the timestamp of the first new rejection and compare it with enrollment or file replacement. Verify that the record actually belongs to a retired endpoint before removing anything. Recheck access after a new key is written. If the file is readable, inspect fresh receiver logs instead of repeating enrollment.

## Disk monitoring

After a prior capacity incident, I expanded the XFS filesystem to 100 GB and added early warnings for the root mount. The manager already collected df -P every 360 seconds. I kept the packaged rules intact and used local XML rules. The table in [EVIDENCE.md](EVIDENCE.md) records the tested behavior. The original full XML for the first three thresholds is not included.

To validate an existing installation, compare the real device and mount format with the sample before testing.

```sh
df -P /
sudo /var/ossec/bin/wazuh-analysisd -t
sudo /var/ossec/bin/wazuh-logtest <<'EOF'
ossec: output: 'df -P': /dev/sda1 100000 75000 25000 75% /
ossec: output: 'df -P': /dev/sda1 100000 90000 10000 90% /
ossec: output: 'df -P': /dev/sda1 100000 97000 3000 97% /
ossec: output: 'df -P': /dev/sda1 100000 100000 0 100% /
EOF
```

These synthetic lines avoid filling a real filesystem. Check each Phase 3 rule ID. A passing syntax test alone cannot establish a live alert. The emergency rule depends on packaged rule 531 and has its own suppression setting. Repeat timing was not measured.
