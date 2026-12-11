# Case Study 01: Hybrid Requirements & Risk Architecture in Cognition Cockpit (CCP)

**Domain:** Medical Device Design Controls & Systems Integration  
**Standards & Frameworks:** ISO 14708 | BSCI NPD Process <-> Design Change Sustaining 
**Tooling:** Cognition Cockpit (CCP), DFMEA / FTA, Statistical Verification Sampling  

### Engineering Impact & Outcomes

- Closed-Loop Traceability: Established bidirectional links between Design Inputs (DI), DFMEA, PHA/FTA, and RCM so changes in risk or reliability propagate directly into requirements.
- Pre-Verification Defect Catch: Gated entry into verification behind an automated orphan-and-gap check (GAP), catching missing requirements or unmitigated hazards before test execution.
- Sustaining-to-NPD Alignment: Unified acquired-technology integration onto a legacy stimulation platform under ISO 14708, ISO 13485, and ISO 14971 controls without losing design-history rigor.

---

## 1. Executive Context: The "Sustaining" Integration Paradox

In medical device development, projects rarely fit neatly into either greenfield New Product Development (NPD) or routine sustaining engineering. On this program at **Boston Scientific (BSCI)**, the objective was to integrate an **acquired technology** onto a **legacy pulse generator platform**. 

Because the effort leveraged an existing platform architecture, the program was administratively classified as a **sustaining / design change** project. In practice, retrofitting novel external subsystems into legacy hardware scrambled the boundary between sustaining maintenance and full-scale NPD:

* **Dual-Source Constraint Collision:** Requirements arrived from two distinct engineering cultures—legacy platform specifications built around established manufacturing baselines, and acquired technology specifications written for standalone operation.
* **Hidden Interface Failure Modes:** Retrofitting across legacy mechanical, electrical, and stimulation interfaces introduced coupling risks that neither requirement set anticipated in isolation.
* **Nonlinear Execution:** Rather than following a textbook waterfall from frozen requirements to verification, the architecture required iterative, risk-driven convergence before design verification could safely begin.

---

## 2. Systems Architecture & Traceability Flow

To govern this hybrid integration without losing Design History File (DHF) rigor, I structured the relational traceability architecture in **Cognition Cockpit (CCP)**. The workflow treats the **DFMEA** not as a late-stage compliance checklist, but as an active discovery engine that exposes specification gaps prior to test execution.

```mermaid
flowchart TD
    %% High-Contrast Dark-Mode Palette
    classDef intake fill:#0f2942,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff
    classDef process fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#eef2ff
    classDef gate fill:#451a03,stroke:#fbbf24,stroke-width:2px,color:#fffbeb
    classDef release fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef risk fill:#450a0a,stroke:#f87171,stroke-width:2px,color:#fef2f2

    subgraph INTAKE ["1. Stakeholder & Regulatory Intake"]
        UN["User Needs & Clinical Workflow<br>(Stimulation Interfaces & Product Lifecycle)"]:::intake
        REG["Regulatory & Standard Baseline<br>(ISO 14708 / ISO 13485 and 14971)"]:::intake
    end

    subgraph COCKPIT ["2. Hardware Requirements Management: Cognition Cockpit"]
        DI["System & Subsystem Design Inputs<br>(Functional, Mechanical, Electrical)"]:::process
        HAZ["Preliminary Hazard Analysis (PHA)<br>& Fault Tree Analysis (FTA)"]:::risk
        DFMEA["Design FMEA<br>(Severity / Occurrence / Detection)"]:::risk
        RCM["Risk Control Measures<br>(Design Mitigations & Alarms)"]:::process
        GAP{"Automated Orphan & Gap Check<br>(100% Bidirectional Traceability?)"}:::gate
    end

    subgraph VV ["3. Verification & Statistical Confidence Gate"]
        TMV["Test Method Validation (TMV)<br>(Gage R&R / Boundary Conditions)"]:::process
        DVP["Design Verification Protocol (DVP)<br>(Attribute & Variable Sampling)"]:::process
        STAT{"Risk-based Verification<br>(Confidence / Reliability, sampling plan, acceptance criteria)"}:::gate
    end

    subgraph RELEASE ["4. Design Transfer & Release"]
        RTM["Final Bidirectional RTM<br>(Verification Evidence Linked)"]:::release
        DHF["Design History File (DHF) Freeze<br>& Regulatory Submission Package"]:::release
    end

    %% Intake to Cockpit Links
    UN --> DI
    REG --> DI
    REG --> HAZ

    %% Cockpit Risk & Requirement Iteration
    DI <-->|Bidirectional Dependence and Iteration| DFMEA
    HAZ --> DFMEA
    DFMEA -->|High RPN / Critical Harm| RCM
    RCM -->|Feeds New Requirement| DI

    %% Pre-Verification Traceability Gate
    DI --> GAP
    RCM --> GAP
    GAP -->|Orphan Requirement| DI
    GAP -->|Unmitigated / Unlinked Risk| DFMEA

    %% Verification & Statistical Gate
    GAP -->|100% Traced| TMV
    TMV --> DVP
    DVP --> STAT

    %% Post-Verification Loop & Release
    STAT -->|Fail / Out-of-Spec| DFMEA
    STAT -->|Pass| RTM
    RTM --> DHF
```

---

## 3. Engineering Execution: From Baseline Assembly to Risk Discovery

### Phase 1: Reconciling Legacy & Acquired Constraints
Rather than blindly inheriting all historical requirements, I audited both the legacy platform specifications and the acquired technology documentation to assemble a unified, non-contradictory constraint suite:
* **Eliminated Redundant & Conflicting Specs:** Resolved tolerance stack-ups, electrical interface boundaries, and environmental limits where legacy and acquired assumptions clashed.
* **Normalized Regulatory Baselines:** Mapped system and subsystem Design Inputs directly to active implantable and quality management standards (**ISO 14708**, **ISO 13485**, and **ISO 14971**) so every inherited requirement had an explicit compliance rationale.

### Phase 2: Using DFMEA as a Gap-Discovery Engine
With initial Design Inputs structured in Cognition Cockpit, the team used **Bidirectional Dependence and Iteration** between Design Inputs (`DI`) and the **DFMEA** to uncover true engineering work:
* **Surfacing Unspecified Interfaces:** Walking failure modes across the legacy-to-acquired boundary revealed missing mechanical and electrical interface constraints that existed in neither source document.
* **Closed-Loop Risk Control:** High-severity or high-RPN failure modes generated formal **Risk Control Measures (`RCM`)**, which fed back directly into Cognition Cockpit as new, testable Design Inputs rather than sitting isolated in a spreadsheet.

### Phase 3: Pre-Verification Orphan & Gap Gate
Before committing lab fixtures or test units to formal verification, I enforced an **Automated Orphan & Gap Check** inside Cockpit:
* **Zero Orphan Requirements:** Verified that every Design Input traced upward to a User Need, Regulatory Standard, or Risk Control Measure, and downward to a planned verification method.
* **Zero Unlinked Hazards:** Confirmed every DFMEA failure mode requiring mitigation was anchored to an active requirement—blocking premature entry into **Test Method Validation (TMV)** until trace completeness reached 100%.

### Phase 4: Risk-Based Verification & DHF Freeze
Once trace integrity passed the pre-verification gate, requirements flowed into **TMV** (establishing measurement capability and boundary conditions) and **Design Verification Protocols (DVP)**:
* **Risk-Tiered Sampling:** Aligned sample sizes, confidence/reliability targets, and attribute vs. variable acceptance criteria directly with the residual risk profile established in the DFMEA.
* **Audit-Ready DHF Output:** Passing verification protocols automatically populated the **Final Bidirectional RTM**, delivering a defensible, audit-ready Design History File package.

---

## 4. Systems Engineering Takeaways

* **Classification Does Not Dictate Risk:** Treating a platform retrofit as routine "sustaining" work masks integration complexity; applying full systems-level traceability early prevents late-stage verification failures.
* **DFMEA Drives Design, Not Just Documentation:** Linking DFMEA bidirectionally to requirements turns risk analysis into a practical tool for scoping engineering effort and exposing interface blind spots.
* **Gate Before You Test:** Enforcing an automated orphan and gap check *prior* to TMV and DVP eliminates wasted test execution on incomplete or unmitigated requirements.

---

[← Back to Portfolio Home](../index.md)
