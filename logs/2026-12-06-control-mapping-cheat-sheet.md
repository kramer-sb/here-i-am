# Control Mapping Cheat Sheet [DRAFT]

Started 2026-12-06. One row per security topic, with where each framework covers it. *Built at the category or family level from general knowledge, so verify every cell against the source document before relying on it*. "No direct match" means I could not point to a specific requirement. Check there next. It does not mean the framework ignores the topic.

How to use it: take a piece of client evidence, find its topic row, then read across to the control in whichever framework the engagement uses. Add sub-controls, your own notes, and a client notes column as you learn more.

| Topic | NIST CSF 2.0 | CIS Controls v8 | NIST 800-53 | ISO 27001:2022 Annex A | SOC 2 (TSC) | HIPAA Security Rule | PCI DSS v4.0 | Typical evidence to request |
|---|---|---|---|---|---|---|---|---|
| Asset inventory | ID.AM | 1, 2 | CM-8 | 5.9 | CC6.1 | 164.310(d) | 12 (scope inventory) | Asset list, CMDB export |
| Risk assessment | ID.RA, GV.RM | No direct match | RA-3 | 6.1.2 (clause), 5.7 | CC3.2 | 164.308(a)(1) | 12.3 | Risk register, last assessment report |
| Policies and governance | GV.PO, GV.RR | No direct match | PM-1, "-1" controls in each family | 5.1, 5.2 | CC5.3, CC1.1 | 164.316 | 12.1 | Policy set, approval dates, review history |
| Access management / least privilege | PR.AA | 5, 6 | AC-2, AC-6 | 5.15, 5.16, 5.18 | CC6.1 to CC6.3 | 164.312(a), 164.308(a)(3) | 7, 8 | User list, role matrix, access review records |
| MFA / authentication | PR.AA | 6 | IA-2 | 8.5 | CC6.1 | 164.312(d) | 8 | IdP or MFA policy screenshots, enrollment report |
| Logging and monitoring | DE.CM, PR.PS | 8, 13 | AU-2, AU-6, AU-12 | 8.15, 8.16 | CC7.2 | 164.312(b) | 10 | Log source list, retention settings, alert samples |
| Vulnerability management / patching | ID.RA, PR.PS | 7 | RA-5, SI-2 | 8.8 | CC7.1 | 164.308(a)(1) (risk management) | 6, 11 | Scan reports, patch SLAs, exception list |
| Secure configuration | PR.PS | 4 | CM-2, CM-6 | 8.9 | CC7.1, CC8.1 | No direct match | 2 | Baseline docs, hardening standards, change tickets |
| Network segmentation / boundary | PR.IR | 12, 13 | SC-7 | 8.20, 8.22 | CC6.6 | No direct match | 1 | Network diagram, firewall rules, segmentation tests |
| Encryption | PR.DS | 3 | SC-13, SC-28 | 8.24 | CC6.1, CC6.7 | 164.312(a)(2)(iv), 164.312(e) | 3, 4 | Encryption settings, key management procedure |
| Backup and recovery | PR.DS, RC.RP | 11 | CP-9, CP-10 | 8.13 | A1.2, A1.3 | 164.308(a)(7) | No direct match | Backup schedule, restore test results |
| Business continuity | RC.RP, GV.OV | No direct match | CP-2 | 5.29, 5.30 | A1.3, CC9.1 | 164.308(a)(7) | No direct match | BCP/DR plan, test or tabletop records |
| Incident response | RS.MA, RS.AN, RS.CO, RS.MI | 17 | IR-4, IR-8 | 5.24 to 5.28 | CC7.3 to CC7.5 | 164.308(a)(6) | 12.10 | IR plan, incident log, tabletop notes |
| Security awareness training | PR.AT | 14 | AT-2 | 6.3 | CC1.4 | 164.308(a)(5) | 12.6 | Training completion report, phishing test results |
| Third-party / vendor risk | GV.SC | 15 | SA-9, SR family | 5.19 to 5.23 | CC9.2 | 164.308(b) | 12.8 | Vendor inventory, due diligence records, contracts |
| Physical security | PR.AA, PR.IR | No direct match | PE family | 7.x (physical controls) | CC6.4 | 164.310 | 9 | Badge access logs, visitor logs, facility policy |

Notes:

- CSF 2.0 cells are categories. Your printed NIST CSWP 29 has the subcategories, so add those as you go.
- ISO "7.x" means the physical controls theme. Look up exact numbers in an Annex A list.
- Useful official crosswalks: NIST publishes mappings between CSF and 800-53, and the AICPA publishes mappings of the SOC 2 criteria to other frameworks.
