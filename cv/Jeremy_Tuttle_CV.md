# Jeremy Benjamin Tuttle
**Medical Device Engineer | Hardware Development & System Quality**  
Saint Paul, Minnesota | [Download Printable PDF (v3.0)](../assets/docs/Jeremy_Tuttle_Medical_Device_Eng_Resume-v3.pdf) | [← Back to Portfolio](../index.md)

---

## Core Competencies & Regulatory Frameworks
* **Systems & Design Controls:** Requirements Tracing (Cognition Cockpit), Design Verification, Test Method Validation (TMV), DFMEA / Fault Tree Analysis (FTA), Root Cause Analysis (CAPA), Interface Boundary Definition
* **Statistical & Data Engineering:** R (Regression, Ensemble Trees, Censored Weibull Reliability, Tidy data), SQL, Alteryx, Access, Python, Minitab
* **Standards & Compliance:** ISO 13485, ISO 14971, ISO 10555 (Catheters), ISO 14708 (Active Implants), IEC 60601 Series, 21 CFR Part 11, GAMP 5 / ISO 80002-2, IEC 62304

```mermaid
flowchart TD
    CORE["Core Competency Model<br/>Industrial Engineering + Medical Device & Data Systems"]

    CORE --> SYS["1. Systems & Design Controls<br/>Requirements Tracing · DFMEA / FTA<br/>Design Verification · TMV"]
    CORE --> REG["2. Regulatory & Quality Systems<br/>ISO 13485 · ISO 14971 · 21 CFR Part 11<br/>GAMP 5 · IEC 62304 · ISO 10555 / 14708 / 60601"]
    CORE --> STAT["3. Statistical & Data Engineering<br/>Censored Weibull · Reliability Modeling<br/>SQL · Alteryx · R · Python · Minitab"]
    CORE --> AI["4. Applied AI & Governance<br/>Workflow Architecture · Model Risk<br/>Structured Change & Traceability"]

    SYS <-->|"Risk & Verification<br/>Alignment"| REG
    STAT <-->|"Empirical Evidence &<br/>Failure Thresholds"| SYS
    AI <-->|"Guardrails, Auditability<br/>& Decision Support"| REG
    STAT -->|"Automated Pipelines &<br/>Analytical Scale"| AI

```
---

## Engineering Experience

### **Boston Scientific** | R&D Engineer *(Converted from Contract to Full-Time)*
*April 2024 – Present | Arden Hills, MN*
* **
* **Development Lifecycle Engineering and Requirements Management:** Design controls in Cognition Cockpit for implantable pulse generator (IPG) while underlying the prototype and design analysis iteration; inputs -> outputs -> methods -> verification <-> risk management.
* **Boundary Modeling & Statistical Characterization:** Developed segmented regression models in R to characterize implantable pulse generator (IPG) spring force behavior across mechanical transition regimes.
* **Test Method Development & Validation:** Authored and validated boundary-condition test methods and protocols for electrical fretting wear under mechanical stress states.
* **Measurement Systems & Regulatory Defense:** Engineered multi-axis force challenge method with built-in validation test points (TMV) and authored technical verification packages supporting PMA regulatory supplement submissions.
* **AI Champion & Enterprise Governance:** Selected to the AI Champions group; identify high-value engineering use cases, pilot model-assisted workflows, and contribute to corporate AI governance and model-risk policies.

### **Prior Medical Device & Precision Manufacturing Roles** *(Abbott, Medtronic, Thermo King, Heraeus)*
*2017 - 2024 | multiple MN locations*
* **Catheter & Mapping System Hardware (Abbott / Medtronic 2022 - 2024):** Executed hardware design verification for electrophysiology catheters interfacing with cardiac mapping systems under ISO 10555 and IEC 60601 standards; built Arduino/Python Hardware-in-the-Loop (HIL) verification bench.
* **Non-Product Software Validation (21 CFR Part 11):** Executed unit, workflow, and boundary/negative validation protocols for laboratory analytical software, enforcing audit trail and electronic signature compliance.
* **Warranty Reliability Pipeline (Thermo King 2021):** Architected an automated Alteryx, R, and SQL pipeline replacing disparate Excel/Access trackers with censored Weibull reliability modeling ($B_{10}$ life) to trigger proactive warranty models.
* **Manufacturing Quality & Process Systems (Heraeus 2017 - 2021):** Led root cause investigations, gauge R&R / measurement system analysis, and process capability improvements across high-precision component lines.

---

## Education
* **B.S., Industrial Engineering**
