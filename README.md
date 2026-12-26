# CS0-004 Study Guide: CompTIA Cybersecurity Analyst (CySA+)

A free, open study guide for the **CompTIA Cybersecurity Analyst (CySA+) (CS0-004)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide) are a one-time paid upgrade.

> **Our CompTIA CySA+ content follows CS0-004 (V4).** CompTIA launched CS0-004 on June 23, 2026. The English CS0-003 exam was due to retire on December 22, 2026. The Japanese, Portuguese and Spanish versions run until March 23, 2027. Source: [CompTIA CySA+ V3 exam page](https://www.comptia.org/en-us/certifications/cybersecurity-analyst/v3/).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Security Operations](#domain-1-security-operations)
  - [Domain 2: Vulnerability Management](#domain-2-vulnerability-management)
  - [Domain 3: Incident Response and Management](#domain-3-incident-response-and-management)
  - [Domain 4: Reporting and Communication](#domain-4-reporting-and-communication)
- [How to study for CS0-004](#how-to-study-for-cs0-004)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CS0-004 |
| Level | Professional |
| Questions | Up to 85 |
| Time limit | 165 min |
| Passing score | 750 / 900 |
| Format | Multiple choice & performance-based |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [CompTIA CySA+ (V4) exam details and objectives](https://www.comptia.org/en-us/certifications/cybersecurity-analyst/v4/) from CompTIA.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Security Operations](#domain-1-security-operations) | 34% | 6 |
| 2 | [Vulnerability Management](#domain-2-vulnerability-management) | 26% | 4 |
| 3 | [Incident Response and Management](#domain-3-incident-response-and-management) | 24% | 3 |
| 4 | [Reporting and Communication](#domain-4-reporting-and-communication) | 16% | 2 |

That is 4 domains and 15 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Security Operations

**Weight: 34%.** System and network architecture in security operations, indicators of malicious activity, investigation tools, threat intelligence and hunting, process improvement and automation, and AI in the SOC.

- [ ] **Explain concepts related to system and network architecture in security operations**
  <br>Logging (ingestion, configuration, integrity and security, time synchronization, retention); operating system concepts (hardening, file structure and critical files, system processes); cloud-native, virtualization, containerization and APIs; mobile and endpoint device management; network architecture (ZTNA, SASE, hybrid cloud); IAM (PAM, authentication and authorization methods, secrets management); encryption; data protection; critical infrastructure (OT, ICS, SCADA).
  - 📖 Lesson: [CySA+ System and Network Architecture: Logging, OS, Cloud, IAM, Encryption and OT](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-system-and-network-architecture/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: A SIEM sees only what is configured at the source and parsed into normalized fields; events without a parser are stored but never match field-based rules.
  - Must know: Protect logs by forwarding them off the host in near real time and keeping the central copy on immutable storage; local copies are controlled by whoever owns the host.
- [ ] **Given a scenario, analyze indicators of potential malicious activity**
  <br>Network indicators (rogue devices, enumeration, anomalous activity, unexpected ports); host indicators (resource consumption, unauthorized software, rogue processes, LOLBins and scripts, file system changes, data exfiltration, unauthorized configuration); application indicators (service disruption, anomalous activity); cloud indicators (anomalous activity, resource compromise); social engineering (typosquatting, URL shorteners); identity indicators (IAM account compromise, unauthorized access, impossible travel); business email compromise.
  - 📖 Lesson: [CySA+ CS0-004 Indicators of Malicious Activity: Network, Host, Application, Cloud and Identity](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-indicators-of-malicious-activity/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Judge every indicator against a baseline and context: the host's role, the destination's reputation and whether an approved change explains it.
  - Must know: A rogue DHCP server shows as a second DHCPOFFER; a cloned MAC flaps between ports while the real device keeps working and no loop evidence exists.
- [ ] **Given a scenario, use tools to determine malicious activity**
  <br>Decoding (CyberChef); packet analysis (Wireshark, tcpdump, Snort, Suricata, Zeek); SIEM log analysis; threat-intelligence platforms (OTX, MISP, OpenCTI); EDR/XDR and MDM; domain and IP reputation (WHOIS, AbuseIPDB, GeoIP); file analysis (strings, VirusTotal, YARA); sandboxing (Joe Sandbox, Cuckoo); pattern recognition (regular expressions, suspicious commands); email analysis (MXToolbox); UEBA (OpenUBA); file formats (JSON, XML, YAML, EVTX); Python, PowerShell and shell script.
  - 📖 Lesson: [CySA+ CS0-004 Tools to Determine Malicious Activity: CyberChef, Wireshark, Suricata, Zeek, YARA, Sandboxes and More](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-tools-to-determine-malicious-activity/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: CyberChef chains operations into a recipe; encoded PowerShell is Base64 of UTF-16LE, so decode Base64 and then UTF-16LE text.
  - Must know: tcpdump -w writes a pcap and -r reads one; BPF capture filters (host, port) differ from Wireshark display filters (ip.dst, http.request.method).
- [ ] **Explain threat intelligence and threat-hunting concepts**
  <br>Threat actors (APT, insider threat); TTPs (heat maps, Pyramid of Pain, MITRE ATT&CK, attribution); confidence (timeliness, relevance, accuracy); collection methods and sources (OSINT, closed-source, sharing); indicators of compromise (collection, analysis, application, atomic vs behavioral); threat modeling (STRIDE); threat mapping; cyber deception.
  - 📖 Lesson: [CySA+ CS0-004 Threat Intelligence and Threat Hunting: ATT&CK, Pyramid of Pain, IoCs, STRIDE and Deception](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-threat-intelligence-and-threat-hunting/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: A hunt starts from a specific, testable hypothesis about behaviour, checked against telemetry you actually hold; its conclusion covers only the systems whose data was searched.
  - Must know: APTs are marked by narrow, deliberate targeting and determination to keep or regain access; common tools, encryption and long dwell alone also fit financially motivated crime.
- [ ] **Explain the importance of efficiency and process improvement in security operations**
  <br>Standardizing processes (team coordination, playbook/runbook creation); streamlining operations (automation and orchestration with SOAR and IaC; data enrichment through rule/alert tuning and dashboards); technology and tool integration (APIs, webhooks, plug-ins).
  - 📖 Lesson: [CySA+ CS0-004 SOC Efficiency: Playbooks, SOAR, IaC, Enrichment, Tuning and Integrations](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-soar-automation-process-improvement/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: A playbook says whether, when and who for a type of incident; a runbook says exactly how to do one task. Disagreement on method calls for a runbook.
  - Must know: Coordinate incidents in one case with owned tasks and a single action log; standardize triage across shifts and regions with one playbook library.
- [ ] **Summarize concepts related to the use of AI in security operations**
  <br>AI risks (hallucinations, data exposure, model poisoning, malicious prompts); governance (legal or regulatory compliance, AI usage policies); use cases (comparing artifacts, analyzing log files, document creation, incident investigation, event correlation, automation and orchestration).
  - 📖 Lesson: [CySA+ CS0-004 AI in Security Operations: Risks, Governance and SOC Use Cases](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-ai-in-security-operations/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Hallucinations are fluent fabrications such as non-existent CVE or patch IDs; ground answers with retrieval, require citations to the evidence, and verify against authoritative sources.
  - Must know: Hallucinations are reduced by supplying and checking facts, not by changing generation settings; retrieval suits private, fast-changing facts better than fine-tuning.

### Domain 2: Vulnerability Management

**Weight: 26%.** Choosing and planning vulnerability scans, reading the output of assessment tools, prioritizing and mitigating findings, and the control, risk and application-security concepts around them.

- [ ] **Given a scenario, implement the appropriate vulnerability scanning method**
  <br>Asset inventory; planning (scheduling, operations, performance, sensitivity levels, segmentation, regulatory requirements); scan types (internal vs external, agent vs agentless, credentialed vs non-credentialed, passive vs active, discovery with mapping scans and device fingerprinting); security baseline scanning (PCI DSS, CIS benchmarks, ISO 27000 series).
  - 📖 Lesson: [CySA+ Vulnerability Scanning Methods: Planning, Scan Types and Baselines](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-scanning-methods/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: The asset inventory comes first: it supplies scope, owners and criticality, and unknown assets found by discovery are reconciled back into it.
  - Must know: In the cloud, key findings to identifiers the platform never reuses (resource IDs) plus owner tags, not to recyclable IP addresses or hostnames.
- [ ] **Given a scenario, analyze output from vulnerability assessment tools**
  <br>Network scanning and mapping (Angry IP Scanner, Masscan); multipurpose tools (Nmap, Metasploit Framework, Maltego, Recon-ng); web application scanners (Burp Suite, ZAP, Nikto); vulnerability scanners (Nessus, Nuclei, OpenVAS); cloud infrastructure assessment (ScoutSuite, Prowler, Trivy, Checkov); breach attack simulation (Atomic Red Team, Caldera).
  - 📖 Lesson: [CySA+ Vulnerability Assessment Tools: Reading Nmap, Nessus, Burp, Prowler and BAS Output](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-assessment-tools/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: An empty report is a clean result only after you prove the checks ran: failed logins, missing API keys, missing read permissions and template filters all produce silence.
  - Must know: Masscan and Angry IP Scanner find hosts and open ports; Nmap -sV identifies what listens. Too high a Masscan rate silently drops results.
- [ ] **Given a scenario, analyze data to prioritize and mitigate vulnerabilities**
  <br>Criteria (exploitability, active exploitation and threat intelligence, asset value, impact, patch availability, true/false positives and negatives); scoring (CVSS metrics, EPSS); context (internal, external, isolated); mitigation (attack surface management, secure coding, patching and configuration management, exceptions, compensating controls); validation of remediation.
  - 📖 Lesson: [CySA+ Vulnerability Prioritization and Mitigation: CVSS, EPSS, Context and Remediation](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-prioritization-and-mitigation/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Priority combines likelihood (exploitability, KEV, EPSS, exposure) with business impact (asset value, which of C/I/A matters); a CVSS base score alone is not a priority.
  - Must know: Confirmed exploitation beats prediction: a KEV-listed or vendor-confirmed exploited flaw normally comes first among reachable systems.
- [ ] **Explain concepts related to control types, risks, and vulnerability management**
  <br>Control types (administrative, technical, physical) and functions (preventative, detective, responsive, corrective); risk concepts (risk appetite, residual and inherent risk); risk strategies (accept, transfer, avoid, mitigate); policies, governance and SLOs; application security (SAST, DAST, SAMM); third-party risk (supply chain, SCA, SBOM).
  - 📖 Lesson: [CySA+ Control Types, Risk Management and Application Security (SAST, DAST, SAMM, SBOM)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-control-types-risk-and-appsec/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Type is what a control is (administrative, technical, physical); function is what it does (preventative, detective, responsive, corrective). Answer the two separately.
  - Must know: Classify a control by what it does today: monitor-only DLP and an IPS on a SPAN port are detective; prevention needs blocking mode and an inline position.

### Domain 3: Incident Response and Management

**Weight: 24%.** Attack methodology frameworks, the incident response process from preparation to post-incident, and hands-on response techniques: triage, evidence, containment, remediation and root cause.

- [ ] **Summarize concepts related to attack methodology frameworks**
  <br>Cyber Kill Chain; Diamond Model of Intrusion Analysis; MITRE ATT&CK.
  - 📖 Lesson: [CySA+ CS0-004 Attack Methodology Frameworks: Cyber Kill Chain, Diamond Model and MITRE ATT&CK](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-attack-methodology-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Kill chain phases in order: reconnaissance, weaponization, delivery, exploitation, installation, command and control, actions on objectives; the furthest phase reached is the last one the evidence proves.
  - Must know: Weaponization happens on the attacker's side and is seen only through payload artifacts; builder artifacts are durable detection content.
- [ ] **Summarize the incident response process**
  <br>Preparation; detection; analysis; containment; eradication; recovery; post-incident.
  - 📖 Lesson: [CySA+ Incident Response Process: Preparation to Post-Incident (CS0-004 3.2)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-incident-response-process/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: The phases run preparation, detection, analysis, containment, eradication, recovery, post-incident, and loop back whenever new evidence appears.
  - Must know: Preparation happens before any incident: contacts, a checked jump kit, out-of-band communications, baselines, central logging and synchronized clocks.
- [ ] **Given a scenario, implement incident response techniques**
  <br>Developing incident response and communication plans; creating playbooks; defining roles; training (tabletop, simulation); log collection, correlation, augmentation and enrichment; alerts and notifications; triage; establishing a timeline; determining severity and impact; prioritization; evidence gathering (chain of custody, data integrity validation, preservation, legal hold); isolating affected targets; escalation; remediation and verification; release from isolation; restoration; root cause analysis; corrective action development.
  - 📖 Lesson: [CySA+ Incident Response Techniques: Triage, Evidence and Recovery (CS0-004 3.3)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-incident-response-techniques/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Incident response plan = definitions, severity, authority; communication plan = who tells whom, when and how; playbook = ordered steps for one incident type.
  - Must know: Assign decision authority before an incident, with trained deputies; tabletop practises decisions, simulation practises hands-on skills safely.

### Domain 4: Reporting and Communication

**Weight: 16%.** Reporting and communicating vulnerability management and incident response: scan reports, scorecards, action plans, inhibitors to remediation, stakeholders, post-incident reports and SOC metrics.

- [ ] **Explain the importance of vulnerability management reporting and communication**
  <br>Vulnerability scan reports; compliance findings; risk scorecards; action plans (escalation, dependencies); inhibitors to remediation (contractual agreements, organizational governance, business process interruption, degrading functionality, legacy and proprietary systems, patch availability); stakeholder identification and communication; metrics and KPIs (trends, top risks, SLAs).
  - 📖 Lesson: [CySA+ Vulnerability Management Reporting: Scan Reports, Scorecards, Action Plans and KPIs](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-vulnerability-management-reporting/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Technical teams get per-host findings, fixes and evidence; owners get their systems' due and overdue items; executives get ratings, trends, top risks and the decisions needed.
  - Must know: Every scan report states scope, exclusions and how hosts were assessed: "no findings" must never be confused with "not scanned" or "partially assessed".
- [ ] **Explain the importance of security operations and incident response reporting and communication**
  <br>Incident declaration and escalation; executive summary; communication plan (stakeholders, legal team, public relations, regulatory reporting agencies, law enforcement, customers); operational security awareness and communication channels; post-incident reporting (after-action report, lessons learned, root cause analysis); shift and incident handover; internal threat intelligence reports tailored to the organization; metrics and KPIs (alert volume, false- and true-positive rates, mean time to close, detect, respond and remediate, phishing campaign click rate).
  - 📖 Lesson: [CySA+ Incident Response Reporting and Communication (CS0-004 4.2)](https://www.savemycert.com/revision/comptia-cysa-plus/cysa-plus-incident-response-reporting-and-communication/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
  - Must know: Analysts escalate confirmed evidence through the documented path; only the role the plan names declares an incident, and severity is raised again when the impact grows.
  - Must know: An executive summary gives business impact, status, residual risk and decisions needed, and states what is confirmed, what is unknown and when you will know.

## How to study for CS0-004

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CS0-004 revision notes](https://www.savemycert.com/revision/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CS0-004 practice questions](https://www.savemycert.com/practice/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CS0-004 mock exam](https://www.savemycert.com/mocks/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CS0-004 cheat sheet](https://www.savemycert.com/cheat-sheet/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CS0-004 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [CompTIA CySA+ (V4) exam details and objectives](https://www.comptia.org/en-us/certifications/cybersecurity-analyst/v4/): the official source (CompTIA)
- [CS0-004 certification overview](https://www.savemycert.com/certifications/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide)
- [CS0-004 revision notes](https://www.savemycert.com/revision/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide): every lesson, free with an account
- [CS0-004 practice questions](https://www.savemycert.com/practice/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide): with an explanation on every option
- [CS0-004 mock exams](https://www.savemycert.com/mocks/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CS0-004 cheat sheet](https://www.savemycert.com/cheat-sheet/comptia-cysa-plus/?utm_source=github&utm_medium=readme&utm_campaign=cs0-004-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by CompTIA. CompTIA Cybersecurity Analyst (CySA+) and CS0-004 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
