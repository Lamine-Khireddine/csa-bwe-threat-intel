# The 7 MISP events of the BWE campaign

[← Back to the README](../README.md) · 📊 [All indicators (CSV)](../iocs/bwe-campaign-iocs.csv)

The exercise produced **seven MISP events**, shared across the consortium of student teams on a common MISP instance. Teams analysed the incidents, enriched each other's events, proposed changes, and correlated them. Our team then consolidated all seven into the final situation report.

> The MISP instance is no longer available. The events below are rebuilt from our [collective situation report](../reports/Collective_Situation_Report.pdf) and the exercise screenshots. **The ATT&CK technique IDs were added for this repository** to make the mapping explicit; the report describes the behaviours in words.

## How we built the events
Following the MISP threat-sharing guidelines from the course:
- **Event info**: a short, meaningful title. **Distribution** and **TLP** tags chosen per event.
- **Attributes** for single values (IP, domain, hash, filename, user account) and **objects** when values belong together (`file`, `email`, `domain-ip`). Indicators usable for detection get the **IDS flag**.
- **Tags and galaxies**: TLP, OSINT source-type and certainty taxonomies, plus MITRE ATT&CK galaxy clusters for techniques.
- **Correlations**: MISP links events that share a value. This is how the separate incidents started to look like one campaign.

---

## Phase 1: reconnaissance and foothold (about a year earlier)

### Event 1 · Spearphishing campaign
- Emails impersonating **"BWE Password Services"** delivered a **malicious attachment**. Once run, it contacted a C2 server at **10.54.32.10:27002**.
- It was detected by a summer trainee.

![Password-expiry phishing email from the exercise](../images/phishing-email-lure.png)

*A password-expiry lure of the kind used in the campaign: a link to "keep the current password" and an executable presented as an "MFA migration patch".*

**ATT&CK:** T1566.001 Spearphishing Attachment · T1566.002 Spearphishing Link · T1204.002 Malicious File · T1571 Non-Standard Port

### Event 2 · Cryptominer on workstation `wsw9`
- An **XMRig** miner disguised as a **JPG image** was found on the workstation of user A. Kjeldsen.
- Our assessment: a **cover payload** hiding a more capable second-stage implant, given the simultaneous phishing and exfiltration.

**ATT&CK:** T1496 Resource Hijacking · T1036.008 Masquerade File Type

### Event 3 · Database exfiltration over DNS
- A full **PostgreSQL dump** from the RADIUS server **10.0.1.13** was sent to **105.112.41.149** as **base64 fragments inside DNS queries**.
- At the same time, users had trouble logging in.
- RADIUS is the authentication backbone, so the stolen data almost certainly included credentials and infrastructure details.

**ATT&CK:** T1048 Exfiltration Over Alternative Protocol · T1071.004 DNS · T1132.001 Standard Encoding · T1005 Data from Local System

## Phase 2: into the OT network (15 March 2026)

### Event 4 · WannaCry delivered to the power-grid HMI
- The **WannaCry** payload (SHA1 `5ff465afaabcbf0150d1a3ab2c2e74f3a4426467`) went from office workstation `wsw1` into HMI `ui1` in the power-distribution control network.
- The delivery channel was **ICMP tunnelling**: about **3.4 MB** of base64 split across **10 echo-request packets**.
- The Agrid control interface was encrypted, and BWE had to switch to the backup HMI `ui2`.
- The key lesson: **ICMP crossed the IT/OT boundary without inspection.**

**ATT&CK:** T1095 Non-Application Layer Protocol · T1132.001 Standard Encoding · T1486 Data Encrypted for Impact · *ICS:* T0815 Denial of View

## Phase 3: information operations and ICS exploit preparation

### Event 5 · Coordinated media campaign (same day as Event 4)
- Within hours of the attack, a wave of negative coverage appeared: **five articles** across a local outlet (IIB), a national one (TAG2) and an international one (GWN), plus a **viral podcast**.
- Their claims: bribery over the valve certification, leaked emails about the coral reef, a second cyberattack, **employee credentials on the darknet**, an HMI screenshot showing water contamination, and unrest near the plant.
- The timing and reach point to a **pre-prepared information operation**. The return of the 2016 coral-reef story suggests continuity with that earlier campaign.

*Influence operations fall outside ATT&CK; this event was tagged as disinformation and OSINT.*

### Event 6 · Darknet evidence (SDHC card recovered by foreign police)
Five screenshots of the attackers' own chats showed:
- the purchase of a **malware-as-a-service kit** (keylogger, crypter, web panel, 24/7 support) by **`mmmmbp`**;
- **27 C2 domains** (12 priority, 15 secondary) run by **`p0ng3ms`**;
- custom **shellcode** (JMP/CALL/POP, **XOR decoder** for antivirus evasion) built by `p0ng3ms` and **`realk1rk`**;
- a **Siprotec protection-relay exploit on UDP/50000**, deliberately designed to be **flagged as Industroyer v1** to mislead attribution;
- a countdown (6-5-4-3) controlled by `mmmmbp`;
- an HMI screenshot with disinfectant at **172 mg/L in tank CA-01** (about 344 times the 0.5 mg/L limit), with pumps **DP-17, DP-27 and DP-37** feeding the whole island.

**ATT&CK:** T1588.001 Obtain Capabilities: Malware · T1583.001 Acquire Infrastructure: Domains · T1587.001 Develop Capabilities: Malware · T1027 Obfuscated Files or Information · *ICS:* T0866 Exploitation of Remote Services · T0836 Modify Parameter

## Phase 4: escalation toward 1 May 2026

### Event 7 · Website defacement and substation intrusion
- **Defacement** of the public WordPress site: *"Countdown to Darkness && Smog"*, announcing an island-wide grid attack on **1 May 2026**. Its style matches the chats in Event 6. The site was installed in 2016 by contractor ATK and **never updated**.
- **4 April 2026**, `diag` server inside a substation control house:
  - **11:44:36**: login with the backdoor account **`swinstall`**, then **`su` to root** four minutes later.
  - 41 seconds after login, **two USB devices** were connected: a Logitech K400 Plus keyboard receiver (`046d:c52b`) and a Kingston DataTraveler 3.0 (`0951:1666`, serial `E0D55EA5358CE371E77B079B`).
  - **18:57**: an unexplained power failure shut down `syslog` and `diag`. The syslog server never came back, so the evidence was lost.

**ATT&CK:** T1491.002 External Defacement · T1190 Exploit Public-Facing Application *(likely)* · T1136.001 Create Account: Local Account · T1036 Masquerading (account name) · T1200 Hardware Additions

---

## Why sharing mattered
Alone, each event looked like a commodity incident: a phishing email, a miner, ransomware, bad press. **Correlated in MISP**, the same infrastructure, timing, writing style and targets connected them into one coordinated campaign. The darknet evidence in Event 6 reached BWE *because* it was shared through the community.
