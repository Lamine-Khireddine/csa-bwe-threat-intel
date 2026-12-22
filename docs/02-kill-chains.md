# T2: Kill chain models compared on real malware

[← Back to the README](../README.md) · 📄 [Full report (PDF)](../reports/T2_Kill_Chains.pdf)

## Goal
Study three attack-lifecycle models, apply each one to three famous malware families, and decide which model is most useful in practice.

## Why behaviour matters more than IOCs
The **Pyramid of Pain** (David Bianco) ranks indicators by how costly they are for an attacker to change. Changing a hash or an IP is trivial; changing **TTPs** (tactics, techniques and procedures) is hard. In hardened environments, attackers "live off the land" with legitimate binaries, so only **behavioural detection** catches them. MITRE ATT&CK is the standard vocabulary for describing that behaviour (tactic → technique → sub-technique → procedure).

## The three models

| | Lockheed Martin Cyber Kill Chain | MITRE ATT&CK | Unified Kill Chain |
|---|---|---|---|
| Structure | 7 linear stages, from Reconnaissance to Actions on Objectives | 14 tactics, hundreds of techniques | 18 stages in 3 phases: **In / Through / Out** |
| Perspective | Defender: where can we break the chain? | Attacker behaviour, from real observations | Both: the whole attack lifecycle |
| Strength | Simple, good for an overview and teaching | Operational detection, threat intel, gap analysis | Covers lateral movement and post-compromise phases |
| Weakness | Perimeter- and malware-centric | Complex, needs context | Most complex, less widely adopted |

## Case studies: ATT&CK highlights

| Malware | Key techniques |
|---|---|
| **WannaCry** (2017, ransomware worm) | T1210 exploitation of remote services (EternalBlue / MS17-010) · T1543.003 Windows service `mssecsvc2.0` · T1083 file discovery · T1486 data encrypted for impact · T1490 inhibit system recovery |
| **NotPetya** (2017, wiper disguised as ransomware, Sandworm) | Supply-chain delivery (M.E.Doc update) · T1003.001 LSASS credential dumping (modified Mimikatz) · T1021.002 SMB admin shares via PsExec · T1047 WMI · T1070.001 clear event logs · T1053.005 scheduled reboot |
| **Emotet** (2014–, modular botnet and loader) | T1566.001/.002 phishing attachments and links · T1059.001 PowerShell · T1547.001 Run keys · T1110.001 password guessing · T1071.001 HTTP C2 · T1041 exfiltration over C2 |

Each malware family is also mapped stage by stage to the Cyber Kill Chain and to the In/Through/Out phases of the Unified Kill Chain in the report.

## Conclusion
The **Cyber Kill Chain** is best for explaining an attack at a high level. **MITRE ATT&CK** is the most practical for day-to-day detection and threat intelligence. The **Unified Kill Chain** gives the most complete picture of an intrusion once the attacker is inside, which matters for campaigns like NotPetya where most of the damage happens after initial access.

*The malware summaries were reformulated with AI assistance, as stated in the report.*
