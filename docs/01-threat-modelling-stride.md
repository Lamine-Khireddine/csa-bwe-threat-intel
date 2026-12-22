# T1: Threat modelling in the banking sector (STRIDE)

[← Back to the README](../README.md) · 📄 [Full report (PDF)](../reports/T1_Threat_Modelling_STRIDE.pdf)

## Goal
Pick a NIS2 sector, choose a threat-modelling framework, justify the choice, and apply it to a real system. We chose **banking** (an *essential* sector under NIS2) and modelled an **online banking system**.

## Why NIS2 matters here
NIS2 applies to medium and large organisations (more than 50 employees or €10M turnover) in critical sectors. For banks it requires risk management, protection measures, prompt **incident reporting**, and **resilience** of critical services. In Finland it is transposed into the national Cybersecurity Act.

## Framework comparison

| Method | Focus | Best for |
|---|---|---|
| **STRIDE** ✅ | Threat categorisation | Technical teams enumerating threats per component |
| PASTA | Attack simulation | High-risk features with strong business impact |
| TRIKE | Asset-based risk levels | Data-sensitive, regulated systems |
| OCTAVE | Organisational risk | Enterprise-wide risk management |
| Attack trees | Goal decomposition | Detailed analysis of attack paths |

**Why STRIDE:** it is widely used in banking, fits existing risk-management frameworks, and gives a simple, systematic way to find threats at **trust boundaries** early in the design phase, when fixes are cheap.

## System modelled
External interactors: online banking client, B2B/B2C payment systems, management staff, and the core banking system (assumed trusted). Main flows: login, queries, settings, transfers, e-payment and administration, drawn as a **data flow diagram** with trust boundaries *Internet/DMZ → LAN → restricted network*.

## Threats found and mitigations

| STRIDE | Where | Threat | Mitigation |
|---|---|---|---|
| **S**poofing | Client → web server | Session hijacking (stolen tokens, no HSTS, cookies without `Secure`/`HttpOnly`) | MFA, HSTS, secure session management |
| **T**ampering | SQL query → database | SQL injection altering queries or authentication data | Parameterised queries, input validation at the trust boundary |
| **R**epudiation | Financial server | No tamper-proof transaction logs, so fraud can be denied | Centralised, read-only, cryptographically time-stamped audit logs |
| **I**nformation disclosure | Financial server → database | Unencrypted internal traffic intercepted by insiders | TLS everywhere internally, AES-256 at rest |
| **D**enial of service | Web → application server | Application-layer resource exhaustion | WAF and rate limiting |
| **E**levation of privilege | Database server | Application connects with a superuser account | Least privilege for service accounts |

*The mitigation table was drafted with AI assistance, as stated in the report.*
