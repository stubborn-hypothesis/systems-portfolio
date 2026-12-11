# Case Study 02: Non-Product Software Validation (21 CFR Part 11) for Automated Analytical Titration

**Domain:** Computer System Validation (CSV) & Laboratory Quality Systems  
**Standards & Frameworks:** 21 CFR Part 11 | GAMP 5 | ISO 80002-2 | ISO 13485  
**Tooling:** Automated Titration Control Software, LIMS, Controlled Document Management System (DMS)  

### Engineering Impact & Outcomes

- End-to-End Runtime Integrity: Enforced approved recipe script checksum verification, read-only recipe locks, and 21 CFR Part 11 electronic signatures prior to automated LIMS data transfer.
- Structured Failure Containment: Isolated defects through a gated Deviation_Gate and Unit_Testing / Workflow_Testing (IQ/OQ/PQ) lifecycle with explicit boundary and negative fault injection.
- Audit-Ready Traceability: Mapped User Requirements (URS) across adjacent QMS and LIMS interfaces through VSR_Release under GAMP 5, ISO 80002-2, and ISO 13485 expectations.
---

## 1. Executive Context: Production Gatekeeping & Recipe Integrity

In medical device manufacturing, analytical laboratory equipment frequently serves as an in-process quality gate—determining whether subassemblies advance to downstream manufacturing steps or release to final packaging. On this validation effort, the target system was **automated titration software** executing critical chemical attribute testing and transmitting disposition data directly into a **Laboratory Information Management System (LIMS)**.

Because the titration software generated electronic records used for lot disposition and automatically fed LIMS, the system required full **21 CFR Part 11** compliance alongside end-to-end data integrity verification. The primary engineering challenge centered on three operational risks:

* **Method & Recipe Configuration Drift:** Each component or subassembly required a specific coded test script ("recipe") defining reagent dosing, endpoint detection, and calculation logic. Any unauthorized edit or version mismatch in a recipe invalidated the analytical method.
* **Automated LIMS Interface Integrity:** Eliminating manual transcription into LIMS reduced human error, but required strict electronic signature binding and payload verification so lot-release decisions could be traced to an authenticated analyst and locked raw curve.
* **Cross-System Validation Boundaries:** The titration software did not operate in isolation; its validation depended directly on adjacent controlled systems—specifically the **Document Management System (DMS)** governing approved method revisions and **LIMS** ingesting the final test results.

---

## 2. Runtime Architecture: Recipe Lock & Electronic Signature Flow

To satisfy 21 CFR Part 11 and prevent unapproved method execution, the runtime workflow enforces a strict sequence across the **Analyst**, **Controlled Document System (DMS)**, **Titration Software**, and **LIMS** before any material disposition occurs.

```mermaid
sequenceDiagram
    autonumber
    actor Analyst as Lab Analyst (RBAC Authenticated)
    participant DMS as Controlled Document System (DMS)
    participant Titration as Automated Titration Software
    participant LIMS as Lab Information Mgmt System (LIMS)

    Note over DMS,Titration: 1. Recipe Version & Integrity Control
    Analyst->>Titration: Select Component / Assembly Lot & Method ID
    Titration->>DMS: Verify Approved Script Checksum & Revision
    alt Recipe Unapproved or Checksum Mismatch
        DMS-->>Titration: Reject Execution (Invalid Method Alert)
        Titration-->>Analyst: Block Run & Log Attempt in Audit Trail
    else Approved Master Recipe Confirmed
        DMS-->>Titration: Load Read-Only Locked Script
        Titration->>Titration: Lock Method Parameters (Disable Mid-Run Edits)
    end

    Note over Titration,LIMS: 2. Automated Execution & Part 11 E-Signature
    Titration->>Titration: Execute Automated Titration & Capture Raw Curve
    Titration->>Analyst: Prompt Electronic Signature (Meaning: "Test Execution")
    Analyst->>Titration: Re-Authenticate (Unique User ID + Password)
    Titration->>Titration: Bind E-Signature + Timestamp + Audit Trail to Record

    Note over Titration,LIMS: 3. Validated Data Transfer & Lot Disposition
    Titration->>LIMS: Transmit Encrypted Result Payload + Checksum
    LIMS->>LIMS: Verify Data Integrity & Evaluate Spec Limits
    LIMS-->>Analyst: Release Material to Next Step / Packaging (or Quarantine)
```

---

## 3. Validation Lifecycle: Risk-Tiered Test Hierarchy

Following **GAMP 5** and **ISO 80002-2** risk-based validation principles, I structured the Computer System Validation (CSV) lifecycle as a gated state progression—verifying atomic Part 11 technical controls before advancing to integrated end-to-end workflows and negative challenge testing.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> URS_Mapping: Define Intended Use & GAMP 5 Risk Tier

    state "1. Requirement & Interface Baseline" as URS_Mapping {
        [*] --> Req_Def: Functional, Security & Recipe Lock URS
        Req_Def --> Ext_Links: Map Adjacent Validated Systems<br>(DMS Document Control & LIMS)
    }

    URS_Mapping --> Unit_Testing: Trace 1-to-1 Test Cases

    state "2. Unit Test Execution (IQ / OQ)" as Unit_Testing {
        [*] --> RBAC_Unit: Role-Based Access & Password Aging
        RBAC_Unit --> Audit_Unit: Time-Stamped Audit Trail (Create/Modify/Delete)
        Audit_Unit --> Recipe_Unit: Script Checksum & Read-Only Lock Verification
        Recipe_Unit --> ESig_Unit: E-Signature Manifestation & Record Linking
    }

    Unit_Testing --> Workflow_Testing: All Unit Protocols Passed

    state "3. End-to-End Workflow & Negative Testing (PQ)" as Workflow_Testing {
        [*] --> Happy_Path: Lot Intake -> Locked Recipe -> LIMS Transfer
        Happy_Path --> Boundary_Neg: Boundary & Negative Challenge Tests<br>(Altered Script, Network Drop, Unauthorized Edit)
        Boundary_Neg --> Cross_Sys: Verify Adjacent System Validation Links<br>(QMS Revision Sync & LIMS Parsing)
    }

    Workflow_Testing --> Deviation_Gate: Defect or Uncontrolled Recipe Drift
    Deviation_Gate --> Unit_Testing: Remediate Config & Re-Execute Regression

    Workflow_Testing --> VSR_Release: 100% Requirements Traced & Verified
    VSR_Release --> [*]: Validation Summary Report (VSR) Approval
```

---

## 4. Engineering Execution: Protocols, Controls & System Linking

### Phase 1: Intended-Use URS & Cross-System Mapping
* **Atomic User Requirements (URS):** Defined clear, testable requirements covering analytical calculation accuracy, role-based access control (RBAC), immutable audit trails, and electronic signature manifestation (printed name, date/time stamp, and signature meaning).
* **Adjacent System Dependency Matrix:** Explicitly mapped every workflow step that relied on external validated platforms—linking recipe revision governance to the **DMS Document Management System** and automated result ingestion to the **LIMS** validation package rather than re-validating external enterprise software from scratch.

### Phase 2: Unit Test Design
Each URS line item was traced 1-to-1 to discrete unit test scripts verifying isolated software functions:
* **Recipe Lock & Checksum Verification:** Confirmed that test scripts could only be authored by administrators, approved via DMS change control, and loaded in a read-only state during production runs—preventing analysts from modifying dosing increments or endpoint thresholds mid-test.
* **Part 11 Electronic Signature & Audit Trail Checks:** Verified that raw titration curves, calculated results, and analyst re-authentication credentials were cryptographically bound together, and that any aborted run or failed login generated a permanent, time-stamped audit entry.

### Phase 3: End-to-End Workflow & Negative Challenge Testing
Once all unit protocols passed, execution advanced to full operational workflows mirroring production lot testing:
* **Positive Production Simulation:** Executed full component-to-disposition runs verifying seamless recipe selection, automated titration, Part 11 signing, and accurate LIMS parsing into lot-release rules.
* **Boundary & Negative Fault Injection:** Deliberately challenged the system with altered script checksums, mid-run network interruptions during LIMS transmission, expired analyst credentials, and unauthorized parameter edits—confirming the software failed safely and blocked unverified lot progression.

### Phase 4: Deviation Resolution & Validation Summary Report (VSR)
* **Controlled Regression:** Any configuration discrepancy or interface mapping defect triggered a formal deviation, requiring root-cause remediation and targeted regression re-execution through the unit test tier.
* **Audit-Ready VSR:** Closed the validation with a signed **Validation Summary Report (VSR)** and 100% Requirements Traceability Matrix (RTM), authorizing the titration system for routine production lot release.

---

## 5. Systems Engineering Takeaways

* **Lock Configuration Before Automating Transfer:** Automating data transfer to LIMS accelerates production throughput, but without strict recipe version and checksum locking at the instrument level, automation only speeds up invalid results.
* **Scope the System Boundary Clearly:** Mapping interfaces to adjacent validated systems (DMS and LIMS) prevents duplicate testing while ensuring no regulatory blind spots exist at handoff boundaries.
* **Negative Testing Proves Compliance:** Proving a system works under nominal conditions demonstrates functionality; proving it blocks altered recipes, dropped packets, and unauthorized edits demonstrates 21 CFR Part 11 compliance.

---

[← Back to Portfolio Home](../index.md)
