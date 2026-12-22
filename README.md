# Cybersecurity Situational Awareness: BlueWater Energy campaign

> Exchange semester coursework · Turku University of Applied Sciences (Finland) · Spring 2026 · team "Irish Pub" (5 students)
> Threat intelligence · MISP · TheHive · MITRE ATT&CK (Enterprise & ICS) · Cyber Kill Chain · Unified Kill Chain · STRIDE · NIST SP 800-61 · NIS2

Over one semester, our team worked as a **threat-intelligence consortium** for **BlueWater Energy (BWE)**. BWE is a fictional critical-infrastructure operator: it supplies all the electricity and drinking water for an island of 1.4 million people. We analysed incidents as they were released, shared our findings with the other teams as **MISP events**, built an incident-response playbook in **TheHive**, and finally merged everything into one **situation report** for BWE's management.

> ℹ️ The MISP and TheHive instances belonged to the course and are no longer accessible. This repository rebuilds the work from our reports, our playbook export and the exercise material.

---

## 🗺️ What's in here

| Assignment | Topic | Where |
|---|---|---|
| **T1** | Threat modelling: STRIDE applied to an online banking system under the NIS2 directive | [`docs/01-threat-modelling-stride.md`](docs/01-threat-modelling-stride.md) · [report (PDF)](reports/T1_Threat_Modelling_STRIDE.pdf) |
| **T2** | Kill chains: Lockheed Martin Cyber Kill Chain vs MITRE ATT&CK vs Unified Kill Chain, applied to WannaCry, NotPetya and Emotet | [`docs/02-kill-chains.md`](docs/02-kill-chains.md) · [report (PDF)](reports/T2_Kill_Chains.pdf) |
| **T3** | A TheHive phishing incident-response playbook (NIST SP 800-61 + MITRE ATT&CK) | [`docs/03-thehive-phishing-playbook.md`](docs/03-thehive-phishing-playbook.md) · [template (JSON)](thehive/phishing-playbook-case-template.json) |
| **MISP** | The 7 MISP events of the BWE campaign, with indicators and ATT&CK mapping | [`docs/04-misp-events.md`](docs/04-misp-events.md) · [IOCs (CSV)](iocs/bwe-campaign-iocs.csv) |
| **Final** | Collective situation report: timeline, threat actors, forecast, recommendations | [`docs/05-situation-report.md`](docs/05-situation-report.md) · [report (PDF)](reports/Collective_Situation_Report.pdf) |

The scenario itself (company, network, assets) is described in [`docs/00-scenario.md`](docs/00-scenario.md).

---

## 🏭 The scenario in 30 seconds

BWE runs a hydroelectric plant, a wave-energy system and a combined water and wastewater facility. It is mostly operational technology (OT) with little attention to IT security. Then, over one year:

```mermaid
timeline
    title BWE campaign as reconstructed from the 7 MISP events
    About a year earlier : Event 1 · Spearphishing impersonating BWE Password Services
                         : Event 2 · XMRig miner disguised as a JPG
                         : Event 3 · Database dump exfiltrated over DNS
    15 March 2026 : Event 4 · WannaCry delivered into the grid HMI over ICMP tunnelling
                  : Event 5 · Coordinated media campaign and podcast
    After 15 March 2026 : Event 6 · Darknet evidence of the attackers' chats, Siprotec exploit, water contamination
    Early April 2026 : Event 7 · Substation server backdoor and USB insertion (4 April)
                     : Event 7 · Website defacement "Countdown to Darkness – 1 May"
```

| Before (power distribution HMI) | After Event 4 (WannaCry on `ui1`) |
|---|---|
| ![Agrid HMI](images/agrid-hmi-before.png) | ![WannaCry ransom screen](images/agrid-hmi-wannacry.png) |

## 🔎 Key findings of our situation report

- **One campaign, not seven incidents.** Correlated in MISP, the events form a **four-phase hybrid campaign**: reconnaissance and credential theft → IT-to-OT lateral movement → information operations and ICS exploit preparation → escalation toward a power-grid attack on **1 May 2026**.
- **IT/OT segmentation was effectively non-existent.** Covert channels (DNS tunnelling, ICMP tunnelling) and a physical USB insertion all crossed the boundary.
- **A real public-health emergency.** An HMI screenshot showed disinfectant at **172 mg/L** in a drinking-water tank, about 344 times the 0.5 mg/L safe limit, with three distribution pumps active.
- **Attribution.** A small technical cell (`mmmmbp`, `p0ng3ms`, `realk1rk`) with genuine ICS skills (a Siprotec exploit on UDP/50000 disguised as Industroyer), backed by a separate influence-operations apparatus. The motive is **disruption, not money**: there was no ransom demand and no wallet.
- **Recommendations**, split into immediate (0–72 h) and long term:
  - stop the affected water pumps
  - contain the substation intrusion
  - block UDP/50000 and the 27 C2 domains
  - reset all credentials
  - meet NIS2 reporting duties
  - longer term: real IT/OT segmentation (data diodes), IEC 62443, an IT+OT SOC, supply-chain and physical security

## 🧰 Tools and frameworks used

| Area | Used for |
|---|---|
| **MISP** | Building and sharing events: attributes, objects, tags (TLP, OSINT taxonomies), galaxies, correlations between teams |
| **TheHive** | Case template with tasks, observables, TLP/PAP, timeline and team supervision |
| **MITRE ATT&CK** (Enterprise & ICS) | Mapping malware and attacker behaviour to tactics and techniques |
| **Cyber Kill Chain / Unified Kill Chain** | Describing attack progression and comparing models |
| **STRIDE**, data flow diagrams | Threat modelling a system at design time |
| **NIST SP 800-61**, NIS2, IEC 62443, ISO/IEC 27035, TIBER-EU | Incident-response lifecycle, regulatory duties, OT security and governance recommendations |

## 🧠 What I learned

- **Correlation is the real value of threat intelligence.** Seven "small" incidents only became a campaign once they were shared and linked in MISP.
- How to write **structured, shareable intelligence**: MISP attributes vs objects, tagging, TLP, and when an indicator should be flagged for detection (IDS).
- How to turn a response process into a **repeatable playbook** in TheHive, with phases, owners, checklists and ATT&CK mapping.
- Thinking about **OT/ICS threats**: covert channels across IT/OT boundaries, safety impact (water dosing), and protocol-level exploits on protection relays.
- **Attribution and motivation analysis**: reading the absence of a ransom demand as a signal, and separating the technical cell from the influence operation.
- Writing for **decision-makers**: prioritised, time-bound recommendations instead of a list of technical findings.

---

## 📁 Repository structure

```
csa-bwe-threat-intel/
├── README.md
├── docs/
│   ├── 00-scenario.md                  # BWE, the island, the network
│   ├── 01-threat-modelling-stride.md   # T1
│   ├── 02-kill-chains.md               # T2
│   ├── 03-thehive-phishing-playbook.md # T3
│   ├── 04-misp-events.md               # the 7 MISP events + ATT&CK mapping
│   └── 05-situation-report.md          # final consolidated assessment
├── reports/                            # the three written reports (PDF)
├── thehive/
│   └── phishing-playbook-case-template.json   # importable TheHive case template
├── iocs/
│   └── bwe-campaign-iocs.csv           # indicators from the 7 events
└── images/                             # screenshots and network map from the exercise
```

---

*Coursework for the Cybersecurity Situational Awareness module, Turku University of Applied Sciences, spring 2026. BlueWater Energy, Galt Island and every person, domain and IP address in the scenario are fictional exercise material. The IP addresses are exercise values, not real infrastructure.*
