# Incident Handler's Journal

A running log of incident investigations and hands-on work with security tools, kept as part of the Google Cybersecurity Certificate coursework. Each entry records what happened, which tools were used, and what I took away from it.

---

## Entry 1

| | |
|---|---|
| **Date:** | 2026-08-20 |
| **Entry:** | 1 |

**Description:**
Responded to a simulated ransomware incident at a small healthcare provider. I worked through a playbook: identifying affected hosts, isolating them from the network, and documenting each step. This covered the Detection and Analysis phase and the start of Containment. (48 words)

**Tool(s) used:**

- Playbook (documented response procedures for ransomware)
- Network diagram and asset inventory for scope checks
- Ticketing system for activity tracking and handoff notes

**The 5 W's:**

- **Who:** Unknown external attacker, possibly after patient data rather than the ransom itself.
- **What:** Ransomware encrypted files on several workstations; a ransom note demanded payment in cryptocurrency.
- **When:** Encryption started after business hours, likely to limit detection.
- **Where:** Workstations in the administrative wing of the hospital network.
- **Why:** Financial gain, or access to health records for resale.

**Additional notes:**
The playbook made the first hour much easier — no guessing about order of operations. Biggest gap: asset inventory was stale, so scoping took longer than it should have.

---

## Entry 2

| | |
|---|---|
| **Date:** | 2026-08-27 |
| **Entry:** | 2 |

**Description:**
Investigated a suspicious file hash flagged by an alert. I looked up the hash on VirusTotal, reviewed how many engines flagged it, checked when it was first seen, and recorded the results. Detection and Analysis phase work. (43 words)

**Tool(s) used:**

- VirusTotal for hash reputation lookup

**The 5 W's:**

- **Who:** An employee downloaded a file from an unverified source; no attacker interaction after that.
- **What:** A flagged executable matching a known malware hash appeared on a workstation.
- **When:** The alert fired in the morning; the download happened the previous evening.
- **Where:** A single workstation in the finance department.
- **Why:** The file was disguised as an invoice updater.

**Additional notes:**
Hash was already well known on VirusTotal — over half the engines flagged it. Quick lookup, fast verdict. The slow part was confirming the file hadn't spread before I got to it.

---

## Entry 3

| | |
|---|---|
| **Date:** | 2026-09-10 |
| **Entry:** | 3 |

**Description:**
Learned the structure of Suricata rules (action, header, options) and ran a custom rule against a sample packet capture. I reviewed alerts in fast.log, then pulled flow data out of eve.json with jq. Detection and Analysis practice. (41 words)

**Tool(s) used:**

- Suricata — open-source IDS/IPS and network analysis tool

**Notes on use:**

- Rules follow the shape: `action protocol source -> destination (options;)`.
- Actions include `alert`, `drop`, `pass`, and `reject`.
- `sid` identifies a rule; `rev` tracks its version.
- I ran `sudo suricata -r sample.pcap -S custom.rules -k none` to replay a capture against my rules.
- `fast.log` gives one line per alert — good for quick checks.
- `eve.json` holds the full event detail; `jq` makes it readable.

---

## Entry 4

| | |
|---|---|
| **Date:** | 2026-09-15 |
| **Entry:** | 4 |

**Description:**
Captured and analyzed network traffic with tcpdump and Wireshark. I filtered packets by protocol and IP, followed a TCP stream, and identified the source and destination of a suspicious connection. Detection and Analysis phase. (38 words)

**Tool(s) used:**

- tcpdump — command-line packet capture
- Wireshark — GUI packet analyzer

**Notes on use:**

- `sudo tcpdump -i eth0 -nn` captures traffic with numeric addresses.
- Filters like `host 172.21.224.2` and `port 80` cut noise fast.
- Wireshark's "Follow TCP Stream" rebuilt a full conversation in seconds.
- Packet inspection beats log guessing when you need to see what was actually sent.

---

## Reflections/Notes

**Were there any specific activities that were challenging for you? Why or why not?**

The packet analysis work took real repetition. Reading raw hex in Wireshark felt slow at first, and I kept missing which fields mattered. It got easier once I stopped trying to read every packet and started filtering hard.

**Has your understanding of incident detection and response changed since taking this course?**

Yes. I used to picture response as mostly cleanup. Now I see how much of the job is disciplined documentation — journaling, playbooks, timelines. The paperwork is what lets the next person act fast.

**Was there a specific tool or concept that you enjoyed the most? Why?**

Suricata. Writing a rule and watching it fire against real captured traffic made detection feel concrete instead of theoretical. Seeing my own alert show up in fast.log was the first time the whole pipeline clicked.

---

*More entries will be added as the course continues. Suggestions and feedback are welcome via issues.*
