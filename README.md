# Multi-Framework GRC Control Cross-Walk & Gap Analyzer
**Role:** Enterprise GRC & Third-Party Risk Lead | **Stack:** Python, Gemini API, Pydantic, Pandas, ipywidgets

[![Open In Colab](https://google.com)](https://colab.research.google.com/github/kurtisbradley254-dot/Multi-Framework-GRC-Control-Crosswalk/blob/main/Multi_Framework_GRC_Control_Crosswalk.ipynb)
)

## 1. Business & Compliance Problem
Enterprise GRC teams auditing third-party vendors and internal cloud environments face massive duplication when mapping security policies across **SOC 2 Trust Services Criteria (TSC)**, **ISO/IEC 27001:2022**, **NIST CSF 2.0**, **NIST SP 800-53 Rev. 5**, **GDPR**, and **PCI-DSS v4.0**. Unverified AI summaries also risk hallucinating compliance when a vendor policy mentions backups or logging without proving mandatory testing or real-time alerting.

## 2. Solution & Multi-Framework Assurance Architecture
Built an automated "Map Once, Comply Many" GRC control cross-walk engine that sanitizes cloud infrastructure identifiers, extracts verbatim policy evidence, and enforces zero-hallucination audit gates:

| Safeguard / Assurance Control | Framework & Standard Mapping | Verified Result |
| :--- | :--- | :--- |
| **1. Cloud Infrastructure & Email Sanitizer** | **Data Minimization & Confidentiality Controls** (ISO 27001 A.8.11 / SOC 2 CC6.1) | Stripped AWS IAM ARNs, internal IPv4 addresses, and compliance contact emails prior to external LLM inference. |
| **2. API Resilience & Fallback** | **Operational Continuity** (NIST CSF 2.0 PR.IR / SOC 2 A1.2) | Automated retry loop with fallback across Gemini models to prevent audit pipeline interruptions. |
| **3. Verbatim Evidence-Only Cross-Walk Gate** | **SOC 2 TSC (CC6, CC7, CC9)**, **ISO/IEC 27001:2022 (A.5, A.8)**, **NIST CSF 2.0**, **NIST SP 800-53**, **GDPR Art. 32**, **PCI-DSS v4.0** | Enforced verbatim quote extraction; passed `IAM` (`FIDO2 MFA`) and `Encryption` (`AES-256-GCM / GDPR DPA`), flagged `Audit Logging` as `POAM_REMEDIATION_REQUIRED` (missing real-time role alerts), and flagged `BCDR` as `FAIL_AUDIT_EXCEPTION` (no DR failover test in 12 months). |
| **4. GRC Lead Sign-Off & POA&M Export** | **Continuous Control Monitoring & Audit Accountability** (NIST CSF 2.0 GV.OV / ISO 27001 Clause 9) | Interactive `ipywidgets` auditor workbench exported verified controls (`verified_controls_crosswalk.csv`) separately from audit exceptions (`grc_poam_gap_register.csv`). |

## 3. Repository Deliverables
* `Multi_Framework_GRC_Control_Crosswalk.ipynb` — Full interactive Google Colab multi-framework GRC auditing pipeline.
* `verified_controls_crosswalk.csv` — Controls verified with verbatim policy evidence across SOC 2, ISO 27001, NIST CSF 2.0, and NIST 800-53.
* `grc_poam_gap_register.csv` — Plan of Action & Milestones (POA&M) gap register capturing partial gaps, audit exceptions, and GRC lead remediation notes.
. Key Findings, Reasoning & Recommendations
* **Finding 1 (Missing Real-Time Privileged Alerting):** While `FinLedger Cloud ERP` demonstrated immutable 90-day SIEM log storage, automated real-time alerting for privileged role changes remained unimplemented (`PARTIAL_GAP` across **SOC 2 CC7.2**, **ISO 27001 A.8.15**, and **NIST CSF 2.0 DE.CM-01**).
 ## 4. Key Findings, Reasoning & Recommendations
* **Finding 1 (Missing Real-Time Privileged Alerting):** While `FinLedger Cloud ERP` demonstrated immutable 90-day SIEM log storage, automated real-time alerting for privileged role changes remained unimplemented (`PARTIAL_GAP` across **SOC 2 CC7.2**, **ISO 27001 A.8.15**, and **NIST CSF 2.0 DE.CM-01**).
  * **Reasoning & Recommendation:** Logged as `POAM_REMEDIATION_REQUIRED` (`POA&M-001`) requiring automated privileged-access alerts prior to the Q3 assurance audit.
* **Finding 2 (Unverified Disaster Recovery Failover):** Cross-region database backups existed, but no formal Disaster Recovery failover test or tabletop exercise had been executed in the past 12 months (`NON_COMPLIANT_GAP` across **SOC 2 CC9.1** and **ISO 27001 A.5.29**).
