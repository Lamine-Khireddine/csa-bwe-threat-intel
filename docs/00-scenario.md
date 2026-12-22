# The scenario: BlueWater Energy (BWE)

[← Back to the README](../README.md)

*All of this is fictional exercise material provided by the course.*

## The island and the company

- **Galt Island**: about the size of Estonia, volcanic terrain, **1,378,000 residents**, most of them in the capital Johnstown. It has a **single groundwater source** and **one undersea internet cable**.
- **BlueWater Energy (BWE)** is the island's only provider of **electricity, freshwater distribution, and wastewater collection and treatment**. Under NIS2, that makes it an essential entity in two sectors (energy and water).
- For 30+ years its core business was a **hydroelectric plant**, plus R&D in submerged **wave-energy conversion**.
- In 2021 BWE bought the water-technology firm TridotFGV and built a **hybrid facility** that connects the sewage and groundwater lines through a **logic-controlled valve system**. This was controversial locally, and the municipality complained about poor access to documents.
- **2016**: a disinformation campaign of unknown origin accused BWE of destroying the coral reef with oil spills. It lasted about 8 months and stopped suddenly. Since then, BWE has suffered **unexplained short service outages**.
- BWE mostly ran **operational technology (OT)** and neglected IT security, so it asked new analysis companies (us) for help.

## The trigger: 15 March 2026

BWE's press release: a cyberattack hit "parts of its IT systems", affecting the **power production plant and the administration**. Power production was shut down. The substations **Murky Bay, Coral City and Unicorn West** stopped distributing power, and BWE switched to secondary OT process control in **under four hours**.

## The network

![BWE segmentation architecture](../images/bwe-network-segmentation.png)

| Zone | Networks | Notable assets (OS from the asset list) |
|---|---|---|
| **Business / enterprise** | 172.16.0.0/24, 172.16.1.0/24, Wi-Fi 10.0.5.0/24 | 12 office workstations `wsw1–12` (Windows 7), CEO laptop (Windows 10), 2 Android barcode PDAs |
| **Facility 1 DMZ** | 10.0.1.0/24 | `historian` (Windows Server 2008), `syslog` (CentOS 6, *offline/not used*), `wordpress` (Ubuntu 14.04), `radius` (CentOS 6, RADIUS + PostgreSQL), `monitor-ws` (Windows 7) |
| **Facility 1 control zone** (water) | 10.0.2.0/24, 10.0.4.0/24 | `f1historian`, `hmi1`, `hmi2` (**Windows XP**), `engineeringws` (Windows 7), `plc` (Modbus) |
| **Facility 2 control zone** (power) | 10.0.7.0/24 | HMI `ui1`, `ui2` (Windows 7), `diag` (RTU diagnostics), `sql` (CentOS 7, PostgreSQL auth backup), `plc2` (Modbus), `rtu` (IEC 104) |

**Weaknesses visible from the documentation alone:**
- End-of-life operating systems everywhere: Windows XP on the HMIs, Windows 7, Windows Server 2008, CentOS 6, Ubuntu 14.04.
- The central syslog server is offline, so there is no centralised log visibility.
- One router (`n13`) connects the office LAN, the office Wi-Fi and the Internet.
- Insecure-by-design industrial protocols (Modbus, IEC 104) in the control zones.

## Reference material used in the exercise

- The water-treatment process follows the reference guide *Disinfection: CT and Microbial Log Inactivation Calculations* (Colorado Department of Public Health and Environment, 2009). We used it to judge the disinfectant concentrations seen in Event 6.
- The *MISP Concepts Cheat Sheet* and the *MISP threat-sharing guidelines* (CIRCL / MISP Project) guided how we built and tagged our events.
