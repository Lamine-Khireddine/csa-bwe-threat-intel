# Collective situation report (final deliverable)

[← Back to the README](../README.md) · 📄 [Full report (PDF)](../reports/Collective_Situation_Report.pdf)

**Date:** 21 April 2026. **Audience:** BWE management. **Sources:** the 7 shared MISP events, contributions from the other teams, MITRE ATT&CK for ICS, NIST CSF 2.0, NIS2, ENISA TIBER-EU, ISO/IEC 27035.

The course coordinator asked four questions. Here is a summary of our answers.

## 1. What will BWE face in the coming days and weeks?

**Short term (until 1 May 2026):**
- 🔴 **An attack on the power grid** on or just before 1 May is the most likely, highest-impact scenario. The attackers already have both pieces: the Siprotec exploit and root access inside the OT perimeter (`swinstall`). The defacement's "arcs, smoke and fireworks" describe the physical effects of relay manipulation: breakers tripping, damaged transformers, fires.
- 🔴 **Renewed water contamination**: the capability that produced 172 mg/L stays in place unless the HMIs and the CA-01 control loop are rebuilt.
- 🟠 **A second information operation**: amplifying any disruption, or BWE's own defensive measures, as proof of incompetence.
- 🟠 **More credential leaks** to keep up the pressure.

**Medium term:**
- If the grid attack succeeds, water pumping and wastewater treatment fail with it, and the island loses power and safe water at the same time.
- If it is stopped, expect a **pivot**: other weaknesses, **supply-chain** routes (contractors such as ATK), or long-dwell reconnaissance until vigilance drops.
- **NIS2 exposure**: BWE is an essential entity in both energy and water, with a **24 h early warning and 72 h notification** duty. It is probably already in breach for some events.

## 2. Who is behind it?

| Handle | Role |
|---|---|
| **mmmmbp** | Buys capability, controls timing: the "project manager" |
| **p0ng3ms** | Technical lead: C2 infrastructure, shellcode, Siprotec exploit |
| **realk1rk** | Deployment and reconnaissance (Metasploit wrapper, target list); most likely physical operator for the USB insertion |
| **czebinz** | Former associate whose tool deal fell through; inactive |

## 3. What kind of actor, and is there more than one?
- **Capability: high-moderate.** They buy commodity tools (malware-as-a-service, Metasploit) like criminals do, but also build **custom ICS exploits and covert IT/OT channels**, well beyond a typical ransomware affiliate.
- **Motivation: disruption, not money.** There is no ransom note, no extortion and no wallet. Poisoning water and attacking the grid cannot be monetised.
- **Type:** an APT-like team with criminal sourcing, either ideological or **contracted by a sponsor** who benefits from destabilising the island. The 2016 coral-reef story suggests the interest is older than this team.
- **Two layers:** a small **technical cell**, and a separate, larger **influence-operations apparatus** (three outlets, a podcast, organised unrest). The leaked tools and target package may also attract **opportunistic** attackers.

## 4. What should BWE do?

**Immediately (0–72 h):**
1. **Public safety first**: check and if needed stop pumps DP-17/27/37, physically disconnect CA-01 dosing from the network, alert the health authorities and issue an advisory.
2. **Contain the substation**: disable `swinstall`, take a **forensic image before remediation**, audit `passwd`, `shadow`, `sudoers` and `/home`, recover the Kingston USB drive, review physical access for 4 April.
3. **Harden before 1 May**: patch or isolate Siprotec relays, **block UDP/50000** everywhere, block the 27 C2 domains and the known C2 IPs, take WordPress offline and replace it with a static page.
4. **Treat every credential as compromised**: rotate all of them, enforce MFA, rebuild RADIUS from clean media.
5. **Communicate**: a factual statement within 24 h, NIS2 notifications to the CERT and regulators, and voluntary disclosure if deadlines were missed.
6. **Hire an independent forensic team** within 72 h.

**Long term:**
- **Real IT/OT segmentation**: data diodes, protocol allow-listing, inspection of DNS and ICMP at boundaries, out-of-band OT management.
- **ICS security under IEC 62443**: inventory, patch cadence, HMIs rebuilt from known-good media, application allow-listing.
- **An IT+OT SOC** with use cases taken from this campaign: base64 in DNS, abnormal ICMP, new USB devices, new local accounts, known C2 domains. Keep **180 days** of flow data.
- **Identity**: unified identity provider, MFA, just-in-time admin access, service-account rotation.
- **Third-party risk**: due diligence, contract clauses, proper handover of contractor-built systems.
- **Physical security** at unmanned sites: CCTV, tamper detection, USB ports disabled or allow-listed.
- **Awareness**: an annual programme and phishing simulations. The phishing was caught by a summer trainee, which is luck, not process.
- **Crisis communications** ready for hybrid and disinformation scenarios.
- **Governance**: ISO/IEC 27001 ISMS, a CISO reporting to the board, TIBER-EU red-teaming, ISO/IEC 27035 incident management.
- **Keep sharing**: join energy and water ISACs and stay in MISP. The early warning in Event 6 came from the sharing community.
