# CS0-004 Sample Questions with Answers

20 worked practice questions for the **CompTIA Cybersecurity Analyst (CySA+) (CS0-004)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CS0-004 practice questions](https://www.savemycert.com/practice/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide) on SaveMyCert.

## Question 1

*Security Operations*

**An analyst is rebuilding an intrusion timeline from firewall, web proxy and domain controller logs. The same outbound session appears to start several minutes apart in each source, so the order of events cannot be trusted. Which change would BEST prevent this problem in future investigations?** Choose one.

- **a.** Raise the logging verbosity on the devices to their debug level
- **b.** Extend the log retention period on the devices to a full year
- **c.** Point the devices' clocks at one common internal NTP time source
- **d.** Forward the devices' logs to the SIEM collector over an encrypted channel

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ More detail per event does nothing about clocks that disagree; the timestamps stay minutes apart.
- **b** ❌ Keeping events longer does not make their timestamps agree.
- **c** ✅ A shared, authoritative time source keeps every device's clock aligned, so events from different sources line up in one timeline.
- **d** ❌ Encrypted forwarding protects logs in transit but keeps each device's wrong timestamp.

**The concept.** Time synchronization is what makes logs from different systems correlate.

**Why this is correct.** Correlation depends on every source stamping events with the same clock. When devices drift, the same session appears at different times in each log and the analyst cannot tell what happened first. Pointing all devices at a common NTP hierarchy fixes the cause. Verbosity, transport encryption and retention are all real logging settings, but none changes the clock that writes the timestamp.

**How to reason it out**

1. Notice the symptom: one event, several different times.
2. Ask which logging setting controls the timestamp itself.
3. Pick clock synchronization to a common source.
4. Reject options that change detail, transport or retention.

> **Exam tip:** If the same event shows different times in different logs, fix time synchronization first.

</details>

📖 Learn this topic: [CySA+ System and Network Architecture: Logging, OS, Cloud, IAM, Encryption and OT](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-system-and-network-architecture/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 2

*Security Operations*

**Every server in a data center synchronizes with the same internal NTP servers. After the spring daylight-saving change, events from one group of web servers appear in the SIEM exactly one hour away from the matching firewall events. What should the analyst recommend?** Choose one.

- **a.** Configure the web servers to write timestamps in UTC rather than local time
- **b.** Point the web servers at a stratum 1 NTP source to remove the timestamp offset
- **c.** Shorten the NTP polling interval so each server's local clock offset shrinks
- **d.** Configure the SIEM to discard web server events whose timestamps arrive out of order

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The clocks are correct; the timestamps are ambiguous. UTC or an explicit offset lets the SIEM place each event correctly whatever the local daylight-saving rule.
- **b** ❌ The clocks already agree through NTP; a more accurate source cannot fix a missing time-zone offset.
- **c** ❌ Polling more often tightens clock accuracy, but the problem is how the local time is recorded, not drift.
- **d** ❌ Dropping events destroys evidence and leaves the one-hour shift on every event that remains.

**The concept.** NTP keeps clocks right; time-zone handling keeps timestamps unambiguous.

**Why this is correct.** An exact one-hour shift that starts at a daylight-saving change is the signature of local-time stamps without an offset, not of clock drift. NTP already keeps the clocks correct, so a better NTP source or faster polling changes nothing. Logging in UTC (or ISO 8601 with an offset) gives the SIEM an unambiguous instant to normalize.

**How to reason it out**

1. Note that all servers already use the same NTP servers.
2. Link the exact one-hour shift to the daylight-saving change.
3. Infer that the web servers record local time without an offset.
4. Recommend UTC or offset-qualified timestamps at the source.

> **Exam tip:** Synchronized clocks still mislead if logs record local time without an offset; log in UTC.

</details>

📖 Learn this topic: [CySA+ System and Network Architecture: Logging, OS, Cloud, IAM, Encryption and OT](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-system-and-network-architecture/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 3

*Security Operations*

**After a server compromise, investigators find the attacker cleared the server's local Security event log. A nightly copy of that log, kept on a second disk in the same server, had also been deleted. Which TWO measures would BEST have preserved the evidence? (Select TWO.)** Choose 2.

- **a.** Raise the maximum size of the server's local Security log to keep more events
- **b.** Enable object-access auditing on the server's system directories as well
- **c.** Run the log copy hourly instead of nightly to the second disk on the server
- **d.** Keep the collected logs on write-once storage with a retention lock applied
- **e.** Forward events in near real time to a collector outside the server's admin control

<details>
<summary>Show answer and explanation</summary>

**Answer: d, e**

- **a** ❌ A bigger local log is still on the compromised host and can be cleared just as easily.
- **b** ❌ More audit categories create more events, but they sit in the same local log the attacker cleared.
- **c** ❌ The copy is still under the attacker's control on the same host, as the deleted nightly copy shows.
- **d** ✅ Write-once (WORM) storage with a retention lock stops even a privileged account from altering or deleting stored logs.
- **e** ✅ Events leave the host as they are written, so clearing the local log afterwards cannot remove them.

**The concept.** Log integrity means getting logs off the host quickly and storing them where they cannot be changed.

**Why this is correct.** An attacker with administrative rights on a host controls everything stored on it, including local logs and local copies. Near-real-time forwarding moves each event beyond the attacker's reach before it can be cleared, and immutable (write-once, retention-locked) storage protects the central copy from deletion or alteration. Larger logs, more audit categories and more frequent local copies all leave the evidence on the compromised machine.

**How to reason it out**

1. Note that the attacker had admin rights on the server.
2. Rule out anything that stores logs on the same host.
3. Choose the control that moves logs off the host as they are created.
4. Choose the control that makes the stored copy unalterable.

> **Exam tip:** Logs that never leave the host can be erased by whoever owns the host; forward them and store them immutably.

</details>

📖 Learn this topic: [CySA+ System and Network Architecture: Logging, OS, Cloud, IAM, Encryption and OT](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-system-and-network-architecture/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 4

*Security Operations*

**Several users on one office floor report that they cannot reach internal applications. Their laptops have addresses in 192.168.0.0/24, but the corporate scope for that VLAN is 10.20.30.0/24. A packet capture on the floor's access switch shows two replies to each DHCPDISCOVER:
```text
DHCPOFFER from 10.20.0.5  (MAC 00:50:56:9a:11:02) yiaddr 10.20.30.88
DHCPOFFER from 192.168.0.1 (MAC b8:27:eb:4c:1a:22) yiaddr 192.168.0.57
```
What is the MOST likely cause?** Choose one.

- **a.** A DHCP relay agent forwarding requests to the wrong scope
- **b.** An exhausted address pool on the corporate DHCP server
- **c.** An ARP spoofing attack impersonating the default gateway
- **d.** An unauthorized DHCP server connected to the floor's network

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A relay forwards to a configured server and the reply still comes from that server's identity; it does not create a second responder with its own MAC on the floor.
- **b** ❌ An exhausted pool would stop offers from 10.20.0.5, not produce offers from a second server in a different private range.
- **c** ❌ ARP spoofing redirects traffic for existing addresses; it does not assign leases from a new subnet.
- **d** ✅ Two servers answer the same DISCOVER, and the second hands out a non-corporate scope. A device nobody provisioned is acting as a DHCP server on the access VLAN.

**The concept.** Rogue devices on the network are a network-related indicator; a rogue DHCP server is one of the most common.

**Why this is correct.** Each DISCOVER receives two offers, one from the known corporate server and one from 192.168.0.1 with a MAC address that belongs to no managed server (the b8:27:eb prefix is registered to the Raspberry Pi Foundation). Clients that accept the faster offer get the wrong subnet and gateway, which can be used to intercept traffic. Pool exhaustion, relay errors and ARP spoofing do not create a second DHCP responder.

**How to reason it out**

1. Note that clients receive an address range the organization does not use.
2. Count the responders in the capture: two servers answer one request.
3. Compare the second responder's MAC with known infrastructure.
4. Conclude a rogue DHCP server and locate its switch port from the MAC address table.

> **Exam tip:** Two DHCP offers from different servers for one request, one of them in an unknown range, means a rogue DHCP server.

</details>

📖 Learn this topic: [CySA+ CS0-004 Indicators of Malicious Activity: Network, Host, Application, Cloud and Identity](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-indicators-of-malicious-activity/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 5

*Security Operations*

**An EDR alert on a finance workstation shows this process command line:
```text
powershell.exe -NoP -W Hidden -enc SQBFAFgAIAAoAE4AZQB3AC0ATwBiAGoAZQBjAHQAIABOAGUAdAAuAFcAZQBiAEMAbABpAGUAbgB0ACkALgBEAG8AdwBuAGwAbwBhAGQAUwB0AHIAaQBuAGcAKAAnAGgAdAB0AHAAOgAvAC8AMQA5ADgALgA1ADEALgAxADAAMAAuADcALwBhACcAKQA=
```
The analyst wants to read the hidden command in CyberChef as clean, readable text. Which recipe should the analyst build?** Choose one.

- **a.** From Base64, then Decode text as UTF-16LE
- **b.** From Base64, then Gunzip
- **c.** From Hex, then Decode text as UTF-8 (65001)
- **d.** From Base64, then Decode text as UTF-8 (65001)

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ PowerShell's -EncodedCommand takes Base64 of the command encoded as UTF-16LE, so decoding Base64 and then reading the bytes as UTF-16LE yields clean text.
- **b** ❌ Base64 is the right first step, but the decoded bytes start with 49 00 45 00 ('I', 'E' in UTF-16LE), not the gzip header 1f 8b, so Gunzip fails; -enc payloads are not compressed unless the script itself decompresses them.
- **c** ❌ The blob contains letters beyond a-f and ends with '=' padding, so it is not hexadecimal; a hex decode fails or produces garbage.
- **d** ❌ Base64 is the right first step, but reading UTF-16LE bytes as UTF-8 leaves a null byte between every character, which is exactly the noise the analyst wants to avoid.

**The concept.** PowerShell -EncodedCommand payloads are Base64 over UTF-16LE text; CyberChef decodes them by chaining operations.

**Why this is correct.** The -enc switch tells PowerShell the argument is a Base64 string of the command in UTF-16LE (Unicode). The alphabet in the alert (mixed case, digits, trailing '=') identifies Base64, ruling out hex. A plain From Base64 already reveals the command, but each character is followed by 0x00 because UTF-16LE spends two bytes on ASCII letters, so reading it as UTF-8 leaves those nulls; decoding the bytes as UTF-16LE (or adding Remove null bytes) gives clean output. The bytes are not gzip data, so Gunzip fails. Here it reveals IEX with Net.WebClient DownloadString, a download-and-execute cradle.

**How to reason it out**

1. Spot the -enc switch on powershell.exe.
2. Identify the alphabet: mixed case, digits and '=' padding mean Base64.
3. Remember that PowerShell encodes the command as UTF-16LE before Base64.
4. Chain From Base64 with Decode text (UTF-16LE) and read the result.

> **Exam tip:** powershell -enc = Base64 of UTF-16LE text: From Base64, then decode as UTF-16LE.

</details>

📖 Learn this topic: [CySA+ CS0-004 Tools to Determine Malicious Activity: CyberChef, Wireshark, Suricata, Zeek, YARA, Sandboxes and More](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-tools-to-determine-malicious-activity/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 6

*Security Operations*

**After an intrusion, the threat intelligence team holds the dropper's SHA-256 hashes, two command-and-control IP addresses, one C2 domain, and notes that the actor harvested logon secrets from LSASS with a renamed ProcDump and then ran commands on other hosts through WMI. The SOC can fund one new detection effort. Which choice would impose the GREATEST cost on the actor to evade?** Choose one.

- **a.** A DNS sinkhole for the C2 domain and known lookalike domains
- **b.** Blocklist entries on EDR agents for the dropper and ProcDump file hashes
- **c.** Behaviour analytics for credential dumping chained with lateral movement
- **d.** Perimeter deny rules for both C2 IP addresses and their /24 ranges

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Domains are low on the pyramid; registering a new domain is cheap, so the actor adapts quickly.
- **b** ❌ Hashes sit at the bottom of the pyramid: recompiling or appending one byte produces a new hash at almost no cost to the actor.
- **c** ✅ Detecting the dump-then-move behaviour targets TTPs, the top of the Pyramid of Pain; evading it means changing how they operate, not just swapping infrastructure or files.
- **d** ❌ IP addresses are easy to change by moving to another VPS or proxy, so the block costs the actor little.

**The concept.** The Pyramid of Pain ranks indicators by how much it hurts the adversary when defenders detect them.

**Why this is correct.** David Bianco's Pyramid of Pain orders indicators from hash values (trivial to change), IP addresses (easy), domain names (simple), network/host artifacts (annoying), tools (challenging) to TTPs (tough). Detecting the behaviour of reading LSASS memory and then spawning processes remotely over WMI forces the actor to change technique, which is expensive. The hash, domain and IP options are all useful short-term blocks, but each can be sidestepped in minutes by recompiling or re-registering infrastructure.

**How to reason it out**

1. List each indicator type you hold.
2. Place each on the Pyramid of Pain from hashes up to TTPs.
3. Pick the detection aimed at the highest level: behaviour.
4. Treat atomic blocks as short-lived support, not the main investment.

> **Exam tip:** Detecting TTPs hurts the adversary most; hashes, IPs and domains are cheap for them to change.

</details>

📖 Learn this topic: [CySA+ CS0-004 Threat Intelligence and Threat Hunting: ATT&CK, Pyramid of Pain, IoCs, STRIDE and Deception](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-threat-intelligence-and-threat-hunting/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 7

*Security Operations*

**A SOC manager is documenting phishing response. Document one sets out the decision points for a reported email, which team owns each stage and when legal must be brought in. Document two lists the exact console steps an analyst follows to purge a malicious message from user mailboxes. Which pair BEST describes the two documents?** Choose one.

- **a.** Document one is a communication plan; document two is a playbook
- **b.** Document one is a playbook; document two is a runbook
- **c.** Document one is a runbook; document two is a playbook
- **d.** Document one is a runbook; document two is a change request

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A communication plan covers who is told what and when, and exact console steps for one task are a runbook, not a playbook. Document one holds decisions and stage owners for an incident type, which is a playbook.
- **b** ✅ A playbook describes how a type of incident is handled: decisions, owners and escalation points. A runbook is the detailed, step-by-step procedure for one technical task such as a mailbox purge.
- **c** ❌ This reverses the terms. The precise, ordered console steps are the runbook; the decision flow with owners and escalation is the playbook.
- **d** ❌ Document one holds decisions, owners and escalation, which is a playbook rather than a runbook. A change request asks for approval to change a system; it is not a reusable procedure an analyst follows to purge messages.

**The concept.** Playbooks and runbooks standardize SOC work at two levels of detail.

**Why this is correct.** A playbook is the procedure for a category of incident: what triggers it, the decision points, who owns each stage and when to escalate (for example to legal). A runbook is the step-by-step technical procedure for one task inside that flow, such as purging a message or isolating a host, written so any analyst gets the same result. Swapping the two is the most common mistake. A communication plan covers notification only, and a change request is an approval record, not a procedure.

**How to reason it out**

1. Ask whether the document holds decisions and owners or exact technical steps.
2. Decisions, owners and escalation for an incident type point to a playbook.
3. Exact, ordered console steps for one task point to a runbook.
4. Check that the other labels describe notification or approval records instead.

> **Exam tip:** Playbook = what to decide and who does it; runbook = exactly how to do one task.

</details>

📖 Learn this topic: [CySA+ CS0-004 SOC Efficiency: Playbooks, SOAR, IaC, Enrichment, Tuning and Integrations](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-soar-automation-process-improvement/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 8

*Vulnerability Management*

**A company is launching a vulnerability management program. The security team has scanner licenses, but the configuration management database is two years out of date and several business units run their own cloud accounts that IT has never reviewed. Which step should the analyst complete FIRST?** Choose one.

- **a.** Compare server builds with the CIS benchmarks
- **b.** Agree maintenance windows for each scan target
- **c.** Build a current inventory of assets and owners
- **d.** Run credentialed scans against the known servers

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Baseline scanning is a later activity; without an inventory there is no reliable list of servers to compare.
- **b** ❌ Scheduling matters, but you cannot agree windows for systems you have not yet identified or assigned to an owner.
- **c** ✅ Scanning can only cover what the program knows exists; an accurate inventory with owners defines the scope and who fixes each finding.
- **d** ❌ Scanning only the known servers leaves the unreviewed cloud accounts and stale records out of scope, so the program starts with blind spots.

**The concept.** Asset inventory is the foundation of vulnerability scanning: it defines scope, criticality and ownership.

**Why this is correct.** Every later planning decision (what to scan, when, how deeply, and who remediates) depends on knowing which assets exist and who owns them. The stale CMDB and unreviewed cloud accounts mean the current scope is unknown. Credentialed scans, scheduling and baseline checks are all valid activities, but each assumes an accurate list of targets.

**How to reason it out**

1. Spot that the stem describes an unknown or stale scope.
2. Recall that scan targets, windows and owners all come from the inventory.
3. Choose the activity that the others depend on.

> **Exam tip:** No inventory, no scope: build the asset inventory before planning scans.

</details>

📖 Learn this topic: [CySA+ Vulnerability Scanning Methods: Planning, Scan Types and Baselines](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-scanning-methods/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 9

*Vulnerability Management*

**A weekly discovery scan of the 10.40.8.0/24 server subnet reports 31 live hosts. The asset inventory lists 17 servers in that subnet, and none of the other 14 hosts have an owner or a record. The analyst has no credentials for those 14 hosts. What should the analyst do NEXT?** Choose one.

- **a.** Reconcile the 14 hosts with the inventory and identify their owners
- **b.** Rescan the 14 hosts with a credentialed scan to collect patch levels
- **c.** Add the 14 hosts to the scanner's exclusion list until owners appear
- **d.** Move the 14 hosts to a quarantine VLAN until they are investigated

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Unknown hosts need an owner and a record before they can be scheduled, scanned properly and remediated; reconciliation is the next step.
- **b** ❌ There are no credentials for unknown hosts, and a credentialed scan still leaves them without an owner to fix anything it finds.
- **c** ❌ Excluding unknown hosts hides exactly the unmanaged systems that are most likely to carry unpatched vulnerabilities.
- **d** ❌ Isolating servers nobody has identified may break production services; containment is an incident action, not the next step for an inventory gap.

**The concept.** Discovery results feed the asset inventory; unknown hosts are reconciled and assigned owners.

**Why this is correct.** Discovery scans exist partly to keep the inventory honest. Hosts that respond but are not inventoried are shadow or rogue assets: the analyst must find out what they are and who owns them so they can be scoped, scheduled and remediated. Excluding them hides risk, quarantining them is a disruptive containment step without evidence of compromise, and a credentialed scan is impossible without knowing what the systems are.

**How to reason it out**

1. Compare the discovery count with the inventory count.
2. Note that the extra hosts have no owner and no credentials.
3. Pick the step that brings them under management rather than hiding or disrupting them.

> **Exam tip:** Discovery finds it, the inventory owns it: reconcile unknown hosts before treating them.

</details>

📖 Learn this topic: [CySA+ Vulnerability Scanning Methods: Planning, Scan Types and Baselines](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-scanning-methods/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 10

*Vulnerability Management*

**A vulnerability analyst sweeps a /16 for every TCP port in well under an hour and gets this output:
```text
Discovered open port 3389/tcp on 10.40.12.7
Discovered open port 445/tcp on 10.40.12.7
Discovered open port 3389/tcp on 10.40.88.21
```
The team now needs the software name and version behind each open port. Which action is BEST?** Choose one.

- **a.** Sweep the same range with Angry IP Scanner to list live hosts
- **b.** Re-run Masscan over the same range with a higher rate
- **c.** Run an Nmap version scan on the two hosts and those ports
- **d.** Run Nikto against both hosts on the ports that were found

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Angry IP Scanner answers which hosts are alive and which ports respond; the live hosts are already known from the output.
- **b** ❌ The output already came from Masscan; scanning faster finds the same open ports and still does not fingerprint the services behind them.
- **c** ✅ Nmap service detection (-sV) probes each open port and matches the responses to name and version the software, which is exactly the missing information.
- **d** ❌ Nikto tests web servers; 3389 (RDP) and 445 (SMB) are not HTTP services, so it has nothing to examine there.

**The concept.** Fast discovery scanners such as Masscan find open ports at very high rates; a multipurpose scanner such as Nmap then fingerprints what is listening.

**Why this is correct.** The lines in the stem are Masscan's output format, which reports open ports only. Identifying the software and version needs service detection, which is Nmap's -sV job, run against just the hosts and ports already discovered. Re-running the discovery tool or a host-liveness sweep adds no version data, and a web server scanner does not apply to RDP or SMB.

**How to reason it out**

1. Recognise the 'Discovered open port' lines as fast-discovery output.
2. Note what is missing: software name and version.
3. Pick the tool that fingerprints services, scoped to the known hosts and ports.
4. Rule out tools that only repeat discovery or only test web servers.

> **Exam tip:** Masscan finds open ports fast; Nmap -sV tells you what is listening on them.

</details>

📖 Learn this topic: [CySA+ Vulnerability Assessment Tools: Reading Nmap, Nessus, Burp, Prowler and BAS Output](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-assessment-tools/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 11

*Vulnerability Management*

**A vulnerability management lead has 4,000 open findings and wants to rank them by a daily-updated estimate of how likely each CVE is to see exploitation activity in the wild over the next 30 days. Which data source BEST meets this requirement?** Choose one.

- **a.** NVD qualitative severity rating
- **b.** CVSS environmental score
- **c.** CVSS v3.1 base score
- **d.** EPSS probability score

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ NVD's Low/Medium/High/Critical label is a band derived from the CVSS base score, so it carries no likelihood information either.
- **b** ❌ Environmental metrics tailor severity to your own systems (security requirements, modified base metrics); they do not forecast exploitation.
- **c** ❌ The base score rates the intrinsic severity of a flaw. It does not change with attacker activity and is not a probability of exploitation.
- **d** ✅ EPSS, published by FIRST, gives each CVE a daily-updated probability (0 to 1) of exploitation activity being observed in the next 30 days, which is exactly the requested measure.

**The concept.** The Exploit Prediction Scoring System (EPSS) estimates the probability that a CVE will see exploitation activity in the next 30 days; CVSS measures severity, not likelihood.

**Why this is correct.** The requirement is a likelihood that is refreshed daily. EPSS is a data-driven model that FIRST recalculates every day for published CVEs and outputs a probability plus a percentile. CVSS base, NVD ratings and CVSS environmental scores all describe how bad a flaw is (in general or in your environment), not how likely it is to be attacked soon, so ranking 4,000 findings by them alone ignores likelihood.

**How to reason it out**

1. Identify what the requirement measures: likelihood of exploitation, over a time window.
2. Separate severity metrics (CVSS, NVD rating) from likelihood metrics.
3. Pick the source that is recalculated daily and expressed as a probability.

> **Exam tip:** CVSS tells you how bad; EPSS tells you how likely in the next 30 days.

</details>

📖 Learn this topic: [CySA+ Vulnerability Prioritization and Mitigation: CVSS, EPSS, Context and Remediation](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-prioritization-and-mitigation/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 12

*Vulnerability Management*

**After an audit found dozens of dormant accounts, the identity team configured the directory so that any account with no sign-in for 45 days is disabled automatically, as the account management policy requires. Which control type is the automatic disabling?** Choose one.

- **a.** Administrative
- **b.** Physical
- **c.** Compensating
- **d.** Technical

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The policy that sets the 45-day rule is administrative, but the control described is the directory automatically enforcing it.
- **b** ❌ Physical controls protect facilities and hardware, such as locks, guards and fences.
- **c** ❌ Compensating describes a substitute for a required control that cannot be implemented; it is not a control type, and nothing is being substituted here.
- **d** ✅ The directory enforces the rule itself, with no person involved, which makes it a technical control.

**The concept.** Control types describe how a control is implemented: administrative (policies, procedures, people processes), technical (enforced by technology) or physical (protecting places and equipment).

**Why this is correct.** The policy that demands the rule is administrative, which makes that option tempting, but the question asks about the automatic disabling, and the directory enforces it in software. That makes it technical. It does not protect a facility, so it is not physical, and compensating is a role a control can play when a required control is impossible, not a type.

**How to reason it out**

1. Separate the policy (the requirement) from the mechanism that enforces it.
2. The mechanism here is the directory acting automatically.
3. Technology enforcing a rule is a technical control.

> **Exam tip:** Policies, procedures, screening and training are administrative; firewalls and encryption are technical; locks and guards are physical.

</details>

📖 Learn this topic: [CySA+ Control Types, Risk Management and Application Security (SAST, DAST, SAMM, SBOM)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-control-types-risk-and-appsec/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 13

*Incident Response and Management*

**A mail gateway quarantined a macro-enabled invoice sent to 40 finance staff, and endpoint telemetry confirms that no recipient opened it. An analyst is documenting the attempt with the Cyber Kill Chain. Which phase is the FURTHEST the intrusion reached?** Choose one.

- **a.** Delivery
- **b.** Installation
- **c.** Exploitation
- **d.** Weaponization

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Delivery is the transmission of the weaponized file to the targets. The email reached the gateway, so this phase happened, and it was stopped there.
- **b** ❌ Installation means a backdoor or persistence was placed on a host. Nothing ran on any endpoint, so nothing was installed.
- **c** ❌ Exploitation needs the payload to run on a victim system. Nobody opened the file, so no code executed.
- **d** ❌ Weaponization (building the macro document) did happen, but on the attacker side and before delivery, so it is not the furthest phase reached.

**The concept.** The Cyber Kill Chain has seven ordered phases: reconnaissance, weaponization, delivery, exploitation, installation, command and control (C2), and actions on objectives.

**Why this is correct.** The weaponized document was transmitted to the targets, which is delivery. Exploitation begins only when the payload triggers on a victim system, and telemetry shows no recipient opened it. Weaponization came earlier and happens on attacker infrastructure, so delivery is the furthest phase reached and the point where the chain was broken.

**How to reason it out**

1. List what actually happened: the file was built, sent and quarantined.
2. Check whether any code ran on a victim host. It did not.
3. Place the last completed action in its phase: transmission to the target is delivery.

> **Exam tip:** A payload that arrives but never runs stops the chain at delivery.

</details>

📖 Learn this topic: [CySA+ CS0-004 Attack Methodology Frameworks: Cyber Kill Chain, Diamond Model and MITRE ATT&CK](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-attack-methodology-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 14

*Incident Response and Management*

**After a user opened a crafted RTF file, EDR recorded a memory-corruption exploit in the word processor, a DLL written to the user's AppData folder and a Run registry key pointing at that DLL. Network sensors show no outbound connection from the host yet. Which Cyber Kill Chain phase has the intrusion MOST recently completed?** Choose one.

- **a.** Actions on objectives
- **b.** Exploitation
- **c.** Installation
- **d.** Command and control

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Actions on objectives (data theft, encryption, lateral spread) come after C2 is established, which has not happened.
- **b** ❌ The memory-corruption exploit is exploitation, but the DLL and Run key came after it, so exploitation is not the most recent completed phase.
- **c** ✅ Writing the DLL and adding a Run key so it relaunches at logon is installation: the adversary has placed a persistent backdoor on the host.
- **d** ❌ C2 needs the implant to contact the attacker. Sensors show no outbound connection yet, so this phase has not started.

**The concept.** Exploitation triggers the attacker's code; installation places a backdoor or persistence mechanism so access survives; C2 follows when the implant calls home.

**Why this is correct.** The sequence shows exploitation (the RTF exploit) followed by installation (DLL on disk plus a Run key for persistence). With no outbound traffic, C2 has not begun. The most recent completed phase is therefore installation.

**How to reason it out**

1. Order the evidence: exploit fires, DLL written, Run key created, no network activity.
2. Map each item: exploit = exploitation; dropped DLL plus persistence = installation.
3. Confirm the next phase (C2) has no evidence, so installation is the latest.

> **Exam tip:** Persistence on the host is installation; the first call home is C2.

</details>

📖 Learn this topic: [CySA+ CS0-004 Attack Methodology Frameworks: Cyber Kill Chain, Diamond Model and MITRE ATT&CK](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-attack-methodology-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 15

*Incident Response and Management*

**During a quarterly review, the SOC lead checks that the response jump kit holds write blockers, a forensic laptop with current tools, spare network cables and an up-to-date contact list for legal counsel and the ISP. Which phase of the incident response process does this work BEST support?** Choose one.

- **a.** Recovery
- **b.** Preparation
- **c.** Detection
- **d.** Post-incident

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Recovery returns affected systems to normal operation after eradication. Nothing has been compromised or restored here.
- **b** ✅ Building and maintaining the toolkit and contact lists before anything happens is preparation: it makes the later phases fast and repeatable.
- **c** ❌ Detection is noticing and reporting signs of a possible incident. Checking a kit when no incident is under way is not detecting anything.
- **d** ❌ Post-incident work follows a specific incident (lessons learned, reporting, retention). This is routine readiness work done in advance.

**The concept.** Preparation covers everything an organization puts in place before an incident: plans, people, tools, access and contacts.

**Why this is correct.** The scenario has no incident at all; the team is making sure the tools and contacts it will need are ready. That is the definition of the preparation phase. Detection and recovery only happen in response to an event, and post-incident work reviews a closed incident.

**How to reason it out**

1. Ask whether an incident is in progress or has just ended.
2. If neither, the activity is readiness work.
3. Readiness work (kits, contacts, tools, training) belongs to preparation.

> **Exam tip:** If it happens before any incident and makes response faster, it is preparation.

</details>

📖 Learn this topic: [CySA+ Incident Response Process: Preparation to Post-Incident (CS0-004 3.2)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-incident-response-process/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 16

*Incident Response and Management*

**A regional retailer is formalizing its incident response program. Leadership wants a document that states who may speak to customers, regulators and the media during a breach, which channels each audience is reached through, and at what point each audience is told. Which document should the security team develop?** Choose one.

- **a.** Data retention policy
- **b.** Communication plan
- **c.** Disaster recovery plan
- **d.** Business continuity plan

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A data retention policy sets how long records are kept and when they are destroyed. It says nothing about breach messaging.
- **b** ✅ A communication plan defines internal and external audiences, the approved spokespeople, the channels used and when each audience is informed during an incident.
- **c** ❌ A disaster recovery plan restores IT systems and data after an outage. It is technical recovery, not stakeholder messaging.
- **d** ❌ A business continuity plan keeps essential business functions running during a disruption. It does not set who speaks to regulators and the media about a breach.

**The concept.** Incident response work produces two plans: the incident response plan (how the organization handles incidents) and the communication plan (who is told what, by whom, when and how).

**Why this is correct.** The requirement is entirely about audiences, spokespeople, channels and timing, which is exactly what a communication plan covers. Continuity and disaster recovery plans deal with keeping or getting operations back, and a retention policy governs record lifetimes.

**How to reason it out**

1. List what the document must contain: audiences, spokespeople, channels, timing.
2. Match that content to the plan whose purpose is stakeholder messaging.
3. Rule out plans focused on operations, IT recovery or records management.

> **Exam tip:** Who says what, to whom, when and over which channel: that is the communication plan.

</details>

📖 Learn this topic: [CySA+ Incident Response Techniques: Triage, Evidence and Recovery (CS0-004 3.3)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-incident-response-techniques/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 17

*Incident Response and Management*

**A threat report on a recent campaign says the actor paired a public exploit for a PDF reader flaw with a remote-access trojan and packaged both inside a fake résumé before any message was sent to the targets. In the Cyber Kill Chain, which phase does this packaging step describe?** Choose one.

- **a.** Weaponization
- **b.** Delivery
- **c.** Installation
- **d.** Reconnaissance

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Weaponization is coupling an exploit with a backdoor into a deliverable payload, here a PDF résumé. It happens on attacker infrastructure before delivery.
- **b** ❌ Delivery is transmitting the payload to the target, by email, web or USB. The report says nothing had been sent yet.
- **c** ❌ Installation happens on the victim host after exploitation. The trojan has only been packaged, not installed anywhere.
- **d** ❌ Reconnaissance is researching and selecting targets (staff lists, email addresses, technologies). Building the payload comes after it.

**The concept.** Weaponization is the attacker-side phase where an exploit and a backdoor are combined into a deliverable payload.

**Why this is correct.** Pairing the PDF reader exploit with a trojan inside a document is the textbook weaponization step. Defenders rarely see it directly because it happens off their network; they learn about it by analysing the artifacts in delivered payloads. Delivery and installation involve the victim and had not happened yet.

**How to reason it out**

1. Note that nothing had been sent to or run on a victim.
2. Identify the action: combining an exploit and malware into one file.
3. Match it to the phase between reconnaissance and delivery: weaponization.

> **Exam tip:** Exploit + backdoor packaged into a file, before sending = weaponization.

</details>

📖 Learn this topic: [CySA+ CS0-004 Attack Methodology Frameworks: Cyber Kill Chain, Diamond Model and MITRE ATT&CK](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-attack-methodology-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 18

*Reporting and Communication*

**A vulnerability analyst must send the results of last night's authenticated scan to the Linux server team, who will install the fixes on their hosts this week. Which report content is MOST useful for this audience?** Choose one.

- **a.** Organization-wide risk rating trend for the last quarter
- **b.** Percentage of assets meeting the remediation SLA by unit
- **c.** Ten highest business risks ranked for the board summary
- **d.** Per-host findings with the CVE, affected package and its fix

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A quarterly trend tells leaders whether exposure is rising or falling. It does not tell an administrator which package to update on which server.
- **b** ❌ SLA performance by unit is a management metric. The server team needs the individual findings, not a percentage.
- **c** ❌ A board-level top-risks list is written in business terms for decision-makers. It leaves out the host and package detail that remediators need.
- **d** ✅ The people doing the work need to know exactly which host, which package and which fix. A technical, per-host view lets them act without re-running the analysis.

**The concept.** A vulnerability scan report is tailored to its audience: remediators need technical, per-asset detail; leaders need summaries, trends and risk.

**Why this is correct.** The Linux team's job is to apply fixes, so the useful report is the technical one: each affected host, the CVE, the vulnerable package or version and the remediation (patch, upgrade or configuration change). Trends, SLA percentages and top-risk lists are management views built from the same data, but none of them tells an administrator what to change.

**How to reason it out**

1. Identify the audience and what they will do with the report.
2. Remediators act on individual findings, so they need host, vulnerability and fix detail.
3. Leaders act on priorities and resources, so they need summaries, trends and metrics.

> **Exam tip:** Technical teams get per-host findings and fixes; executives get risk, trends and metrics.

</details>

📖 Learn this topic: [CySA+ Vulnerability Management Reporting: Scan Reports, Scorecards, Action Plans and KPIs](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-management-reporting/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 19

*Reporting and Communication*

**A system owner reads this month's vulnerability scan report, sees no findings listed for her subnet, and tells management the subnet is clean. The analyst later learns the subnet had been removed from the scan's target ranges during a migration. Which report element would MOST likely have prevented this misunderstanding?** Choose one.

- **a.** Remediation guidance attached to each reported item
- **b.** A statement of scan scope, exclusions and credentials used
- **c.** Severity ratings based on the CVSS base score of each finding
- **d.** A comparison of finding counts with the previous scan

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Remediation guidance helps fix what was found. It says nothing about the parts of the network the scan never reached.
- **b** ✅ Stating what was and was not scanned (and how) lets a reader tell 'no findings' apart from 'not scanned'. That is the gap that misled the owner.
- **c** ❌ Severity ratings describe findings that exist. With the subnet excluded there were no findings to rate, so ratings would not reveal the gap.
- **d** ❌ A comparison might show a drop for the subnet, but a drop is easily read as progress. Only an explicit scope and exclusions statement shows the subnet was not scanned.

**The concept.** A scan report must state its scope: the targets, exclusions, scan type and credentials. Without it, an absence of findings can be mistaken for an absence of vulnerabilities.

**Why this is correct.** Readers of a scan report assume it covers their assets. Documenting the scope, the exclusions and whether the scan was credentialed tells them how far the results can be trusted. Severity ratings and remediation steps only describe findings that were produced, and a period-over-period comparison can make an unscanned subnet look like an improvement.

**How to reason it out**

1. Ask why 'no findings' was misread.
2. The subnet was not scanned, so the report needed to say what it covered.
3. Scope, exclusions and scan method are the elements that show coverage.

> **Exam tip:** No findings is not the same as not vulnerable: every scan report states its scope and exclusions.

</details>

📖 Learn this topic: [CySA+ Vulnerability Management Reporting: Scan Reports, Scorecards, Action Plans and KPIs](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-management-reporting/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

## Question 20

*Reporting and Communication*

**After a ransomware incident, the CISO asks an analyst to write the one-page opening section of the incident report. The board will read only this page before voting on a request to replace the endpoint protection product. What should this section mainly contain?** Choose one.

- **a.** Indicators of compromise, affected hostnames and the malware file hashes
- **b.** Business impact, current status, remaining risk and approvals requested
- **c.** The root cause analysis method with supporting log excerpts
- **d.** A minute-by-minute timeline of each analyst action and the tools used

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ IOCs and hashes are useful to the SOC and to sharing partners, but they do not help a board decide on funding.
- **b** ✅ An executive summary gives non-technical leaders what they need to decide: what it cost the business, where things stand, what risk remains and what they are being asked to approve.
- **c** ❌ RCA detail and log evidence support the technical findings; a board summary states the conclusion in business terms instead.
- **d** ❌ A detailed timeline belongs in the body of the report or the after-action report, not on the page leaders use to decide.

**The concept.** The executive summary is the short, non-technical opening of an incident report written for senior leaders.

**Why this is correct.** Leaders read the executive summary to understand impact and to make decisions, so it states business impact, status, residual risk and the decisions or resources requested. Technical evidence such as IOCs, timelines and log excerpts is real report content, but it sits in the body or appendices where technical readers will use it.

**How to reason it out**

1. Identify the audience: board members who are not security specialists.
2. Identify their purpose: a funding decision.
3. Keep the content that supports that decision (impact, status, risk, the request) and move technical evidence to the body.

> **Exam tip:** Executive summary = business impact and decisions, in plain language; evidence goes in the body.

</details>

📖 Learn this topic: [CySA+ Incident Response Reporting and Communication (CS0-004 4.2)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-incident-response-reporting-and-communication/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)

---

[← Back to the CS0-004 study guide](README.md)
