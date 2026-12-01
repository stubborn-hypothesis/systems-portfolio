```mermaid
sequenceDiagram
    autonumber
    actor Analyst as Lab Analyst (RBAC Authenticated)
    participant QMS as Controlled Document System (QMS)
    participant Titration as Automated Titration Software
    participant LIMS as Lab Information Mgmt System (LIMS)

    Note over QMS,Titration: 1. Recipe Version & Integrity Control
    Analyst->>Titration: Select Component / Assembly Lot & Method ID
    Titration->>QMS: Verify Approved Script Checksum & Revision
    alt Recipe Unapproved or Checksum Mismatch
        QMS-->>Titration: Reject Execution (Invalid Method Alert)
        Titration-->>Analyst: Block Run & Log Attempt in Audit Trail
    else Approved Master Recipe Confirmed
        QMS-->>Titration: Load Read-Only Locked Script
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

```mermaid
stateDiagram-v2
    direction TB

    [*] --> URS_Mapping: Define Intended Use & GAMP 5 Risk Tier

    state "1. Requirement & Interface Baseline" as URS_Mapping {
        [*] --> Req_Def: Functional, Security & Recipe Lock URS
        Req_Def --> Ext_Links: Map Adjacent Validated Systems<br>(QMS Document Control & LIMS)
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