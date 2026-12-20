# Incident evidence preservation checklist

Most incident evidence is not destroyed by the attacker. It is destroyed by well-meant recovery work: reboots, reimages, log rollover, key rotation and cleanup. Preserve evidence in order of how fast it disappears, and capture before you reboot, reimage or restore.

The ordering follows the "order of volatility" in [RFC 3227](https://www.rfc-editor.org/rfc/rfc3227), adapted to a modern stack.

## Order of capture

| Order | Evidence | Safe first step | Red flag |
|---|---|---|---|
| 1 | Memory, running processes, open connections | Isolate the host from the network, leave it running, call the person who can capture memory | "We rebooted it to be safe" |
| 2 | Cloud control-plane and identity logs | Export to a separate, write-once store held by another team | Logs live only in the compromised account |
| 3 | Firewall, proxy, WAF and DNS logs | Extend retention and copy the current window | Retention reduced during the incident |
| 4 | Application and authentication logs | Copy with hashes and the collection time | Excerpts pasted into chat |
| 5 | Disk images or cloud snapshots | Snapshot or image before any rebuild; work on copies | Reimage first, "then we will check" |
| 6 | Email, chat and ticket records | Place a deletion hold on the case | Auto-delete rules left running |
| 7 | Backups and configuration history | Mark the last known-good set read-only | Restore overwrites the only copy |
| 8 | Physical devices and removable media | Tag, bag and log each item | No record of who held it |

## Contain and preserve together

1. **Isolate, do not power off.** Cut network paths with a firewall rule or security group change. Record the time and the exact change.
2. **Record the live state.** List processes and connections; capture memory if someone qualified is available. If not, write that down.
3. **Snapshot or image** before anything is rebuilt.
4. **Hash and store** each artefact in a read-only location; note the hash in the custody record.
5. **Then remediate**: rebuild, rotate and restore, working from the copy.

If a business decision cannot wait, such as revoking an API key, record the state in the same step: a timestamped screenshot, an exported configuration or an audit log entry.

## Chain of custody

Keep one line per item: what it is, where it came from, who collected it and when, how (tool and version), its hash, where it is held and who has accessed it since. Use the [custody record template](custody-record-template.csv).

Reference: [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final).

Full guide: [Incident evidence preservation: what to capture first](https://xanysec.com/blog/incident-response-evidence-preservation-capture-first/)

---
© AnySec B.V · [CC BY 4.0](../LICENSE) · https://xanysec.com/
