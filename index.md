# Jeremy Benjamin Tuttle
**Medical Device Engineer | Systems & Quality Methods**  
Saint Paul, MN | [Download PDF CV (v3.0)](assets/docs/Jeremy_Tuttle_Medical_Device_Eng_Resume-v3.pdf) | [Web CV](cv/Jeremy_Tuttle_CV.md)

---

## Systems Engineering Philosophy
Complex hardware and regulated environments fail most often at **unverified interfaces**—between mechanical tolerances and electrical loads, between raw test data and statistical confidence, or between user needs and verification protocols. 

Trained in Industrial Engineering and hardened in Class II/III medical device R&D and manufacturing quality, I approach engineering problems through **design controls, requirements traceability, statistical modeling, and closed-loop root cause architecture**.

---

## Systems Architecture Trajectory (`Conflict → Method`)

<div class="tilt-stage" id="trajectory-stage">
  <div class="trajectory-grid">
    <div class="traj-card card-mfg">
      <div class="traj-header">Precision Manufacturing</div>
      <div class="traj-org">Heraeus Medical Components</div>
      <div class="traj-box conflict">
        <strong>Conflict</strong>
        High-precision micro-component yield &amp; process drift
      </div>
      <div class="traj-arrow">↓</div>
      <div class="traj-box method">
        <strong>Method</strong>
        Statistical process control, tolerance stack-up &amp; root-cause isolation
      </div>
    </div>

    <div class="traj-card card-rel">
      <div class="traj-header">Reliability Engineering</div>
      <div class="traj-org">Thermo King / Medtronic</div>
      <div class="traj-box conflict">
        <strong>Conflict</strong>
        Design failure modes, test methods &amp; legacy data stacks
      </div>
      <div class="traj-arrow">↓</div>
      <div class="traj-box method">
        <strong>Method</strong>
        Cloud analytics (Alteryx, SQL, R), censored Weibull &amp; DFMEA
      </div>
    </div>

    <div class="traj-card card-dc">
      <div class="traj-header">Design Controls</div>
      <div class="traj-org">Abbott / Boston Scientific</div>
      <div class="traj-box conflict">
        <strong>Conflict</strong>
        Sustaining vs. NPD lifecycle ("the child is the parent of the adult")
      </div>
      <div class="traj-arrow">↓</div>
      <div class="traj-box method">
        <strong>Method</strong>
        Requirements tracing, DFMEA &rarr; FTA &amp; test method validation
      </div>
    </div>

    <div class="traj-card card-ai">
      <div class="traj-header">Active Implantable R&amp;D &amp; AI</div>
      <div class="traj-org">Boston Scientific</div>
      <div class="traj-box conflict">
        <strong>Conflict</strong>
        Fast-moving AI workflows vs. slow implantable hardware design
      </div>
      <div class="traj-arrow">↓</div>
      <div class="traj-box method">
        <strong>Method</strong>
        Human-governed tracing workflows &amp; machine-assisted gap discovery
      </div>
    </div>
  </div>
</div>

## Engineering Case Studies
```mermaid
flowchart TD
    %% High-Contrast Dark Mode Palette
    classDef req fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#eef2ff
    classDef ver fill:#14332b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef mfg fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef rel fill:#3b2611,stroke:#f59e0b,stroke-width:2px,color:#fef3c7

    CS1["1. Requirements & Risk Architecture<br/>Case Study 01 · Cognition Cockpit<br/>Bidirectional DI ↔ DFMEA / FTA & Gap Gates"]:::req

    CS4["2. Automated Verification & HIL Metrology<br/>Case Study 04 · Catheter Actuation<br/>Closed-Loop Servo + OpenCV + GAMP 5 TMV"]:::ver

    CS2["3. Manufacturing & Lab Data Integrity<br/>Case Study 02 · Analytical Titration<br/>21 CFR Part 11 · Script Locks & LIMS Sync"]:::mfg

    CS3["4. Post-Market Field Reliability & CAPA<br/>Case Study 03 · Warranty Pipeline<br/>SQL · Alteryx · Censored Weibull (B10 / Beta)"]:::rel

    CS1 -->|"Design Inputs &<br/>Acceptance Criteria"| CS4
    CS4 -->|"Validated Test Methods &<br/>Release Specifications"| CS2
    CS2 -->|"Lot Release Quality &<br/>Traceable Production Data"| CS3
    CS3 ==>|"Field Failure Physics &<br/>CAPA Feedback Loop"| CS1

```

* **[Case Study 01: Hybrid Requirements & Risk Architecture in Cognition Cockpit (CCP)](case-studies/01-cockpit-tracing.md)**  
  *End-to-end bidirectional traceability, DFMEA-driven gap discovery, and pre-verification orphan gating for integrating acquired technology onto a legacy stimulation platform (ISO 14708 / ISO 13485 / ISO 14971).*

* [**Case Study 02: Non-Product Software Validation (21 CFR Part 11)**](case-studies/02-part11-validation)
  *Risk-tiered validation architecture, audit trail verification, and unit-to-workflow test sequencing for laboratory analytical software (GAMP 5 / ISO 80002-2).*

* [**Case Study 03: Warranty Reliability Data Pipeline**](case-studies/03-warranty-pipeline)
  *Automated ETL and statistical reliability pipeline transitioning fragmented Excel/Access trackers into Alteryx, R, and SQL with censored Weibull modeling ($B_{10}$ life, $\beta$ shape parameters).*

* [**Case Study 04: Hardware-in-the-Loop (HIL) Automation** ](case-studies/04-HIL-method-validation)
  *Arduino/Python automated hardware test bench for reliability requirements, and test method validation.*

