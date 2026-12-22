# T3: A TheHive phishing incident-response playbook

[← Back to the README](../README.md) · 🧩 [Case template (JSON)](../thehive/phishing-playbook-case-template.json)

## Why we built it
Phishing is one of the most common attack vectors, and investigations are inconsistent without a fixed structure. We built a **TheHive case template** so every phishing case follows the same steps, the work can be split between analysts, and every phase of the attack lifecycle is covered.

## Design: NIST SP 800-61 + MITRE ATT&CK
- **NIST SP 800-61** gives the *process*: Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity.
- **MITRE ATT&CK** gives the *attacker behaviour*: each task lists the techniques it helps confirm.
- Together they provide a structured response plus technical visibility, and better input for detection tuning and threat intelligence.

**Template settings:** severity *High* (3), **TLP:AMBER**, **PAP:AMBER**. Case tags use the Unified Kill Chain and CSIRT case-classification taxonomies, for example `unified-kill-chain:Initial Foothold="social-engineering"` and `csirt_case_classification:incident-category="email"`.

## The 9 tasks

| # | Phase (NIST) | Task | ATT&CK |
|---|---|---|---|
| 1 | Detection & Analysis | **Validate the phishing email**: reporter, original `.eml`, timestamps, affected mailboxes | T1566 |
| 2 | Detection & Analysis | **Extract email IOCs**: sender, reply-to, recipients, domains (typosquatting), URLs, attachments → observables | T1566.001, T1566.002 |
| 3 | Detection & Analysis | **Analyse headers**: `Received` path, SPF, DKIM, DMARC, sending IP, From/Return-Path mismatch | T1566, spoofing |
| 4 | Detection & Analysis | **Analyse URLs**: structure, displayed vs real link, reputation, redirections, purpose (credential harvesting, download…) | T1566.002, T1204 |
| 5 | Detection & Analysis | **Analyse attachments**: hashes and threat-intel lookup, metadata, macros; sandbox (processes, network, files); payload objective | T1566.001, T1204.002 |
| 6 | Detection & Analysis | **Determine scope**: who clicked, opened or entered credentials; all recipients; suspicious logins; exposed endpoints | — |
| 7 | Containment, Eradication & Recovery | **Contain**: block domains and IPs, purge emails from all mailboxes, lock and reset accounts plus MFA, isolate hosts (forensic snapshot first), clean, document | — |
| 8 | Post-Incident | **Classify**: spam / phishing / spearphishing / BEC / malware delivery, severity, tag the case, final ATT&CK list | all |
| 9 | Post-Incident | **Lessons learned**: detection and response gaps, filter and SIEM tuning, awareness campaign, update the playbook | — |

The checklist of Task 3 was drafted with AI assistance (noted in the template).

## Tested on a real case: ransomware delivered by email
We ran the playbook in TheHive on the course case *"CSA Trainer 2 – Ransomware infection via e-mail"* (CryptoLocker-style):

| Time (2022-03-24) | Event |
|---|---|
| 11:42:43 | Phishing email received, impersonating a known contact |
| 11:47:27 | Attachment opened and executed |
| 11:47:28 | Malware established persistence |
| 12:08:18 | C2 contacted, public key retrieved |
| 12:08:19 | Public key stored in the registry (`HKCU\SOFTWARE\CryptoLocker\PublicKey`) |
| 12:25:04 | File encryption started |
| 2022-03-25 08:39:21 | Victim reported the incident to the authorities |

Observables recorded in the case included the **Bitcoin ransom address** and the **registry key** holding the RSA public key.

## Supervision
TheHive timestamps every task and observable. The incident manager can therefore see **who did what and when**, spot tasks that took too long, and improve the playbook after each case.

## Import the template
In TheHive 5: **Organisation → Case templates → Import**, then select [`phishing-playbook-case-template.json`](../thehive/phishing-playbook-case-template.json). Analyst names and email addresses were removed from the export, so assign task owners after import.
