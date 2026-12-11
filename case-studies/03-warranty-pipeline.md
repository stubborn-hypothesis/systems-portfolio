# Automated Warranty Reliability Pipeline & Censored Weibull Modeling

**Domain:** Commercial Transport HVAC & Refrigeration Reliability Engineering (Thermo King)  
**Architecture & Stack:** SQL, Alteryx, Embedded R (Weibull MLE), AWS Data Warehousing  
**Core Methodologies:** Relational Schema Normalization, Right-Censored Life Data Analysis, Statistical Process & CAPA Escalation

### Engineering Impact & Outcomes

- Eliminated Manual Tool Handoffs: Replaced fragmented Excel and Access trackers and manual Minitab/ReliaSoft exports with a repeatable SQL \rightarrow Alteryx \rightarrow embedded R pipeline writing back to AWS.
- Unbiased Right-Censoring: Modeled calendar-day exposure across both failed units and active right-censored cohorts relative to a fixed cutoff date, preventing downward life-estimate bias.
- Earlier Wear-Out & CAPA Visibility: Automated Weibull shape (\beta), scale (\eta), and B_{10} life extraction across commercial transport platforms (Truck, Bus, Rail, Marine) to flag wear-out trends (\beta > 1) for root-cause and CAPA escalation.
---

## Executive Context

Across commercial transport segments—including bus air conditioning, commercial trucking freezer units, rail, and marine transport—field reliability depends on detecting degradation modes early across diverse operating duty cycles. Historically, warranty and field failure pipelines were assembled manually across disconnected Microsoft Excel spreadsheets, a local Microsoft Access database, and passive AWS storage that functioned strictly as a raw file repository without downstream compute. To estimate reliability parameters, engineers had to manually extract subsets of claims and re-import them into standalone statistical tools such as Minitab and ReliaSoft.

This fragmented workflow created three systemic bottlenecks:

1. **Analytical Latency & Manual Friction:** Every parameter update required repetitive manual data cleaning, spreadsheet joins, and desktop exports—delaying visibility into emerging field failure trends.
2. **Inconsistent Right-Censoring Boundaries:** Without a unified relational model tying failed units back to total shipped and active fleet cohorts, unfailed (suspended) units were difficult to account for consistently across product lines, risking downward bias in life estimates.
3. **Lack of Scalable Baseline Modeling:** Reliability parameters could not be systematically refreshed or compared across platforms and component families without duplicating manual effort.

Joining the organization during its initial onboarding of Alteryx, I architected an automated, end-to-end reliability data pipeline that transformed raw AWS-landed records into structured warehouse tables and programmatically executed censored Weibull baseline models using R directly inside Alteryx.

---

## Systems & Data Architecture

### 1. Relational Warranty Warehouse Schema (`erDiagram`)

To eliminate flat-file duplication and enforce referential integrity between manufacturing records and field claims, raw operational feeds were normalized into four core warehouse tables written back to AWS:

* **`ASSET_REGISTRY`:** Anchors every serialized HVAC or refrigeration assembly to its transport platform (`Truck`, `Bus`, `Rail`, `Marine`), assembly model, manufacturing plant, and commissioning date.
* **`WARRANTY_CLAIMS`:** Normalizes claim events against standardized part and failure mode codes, linking each failure back to a valid serialized asset.
* **`CENSORED_COHORT_DAYS`:** Computes calendar-day exposure (`days_to_event`) for every unit in a cohort relative to a deterministic extraction cutoff date, explicitly tagging active units as right-censored suspensions (`event_indicator = 0`) alongside confirmed failures (`event_indicator = 1`).
* **`WEIBULL_BASELINES`:** Stores versioned statistical outputs—shape ($\beta$), characteristic life ($\eta$), and $B_{10}$ life in calendar days—at the platform and component cohort level.

```mermaid
erDiagram
    ASSET_REGISTRY ||--o{ WARRANTY_CLAIMS : "generates"
    ASSET_REGISTRY ||--|| CENSORED_COHORT_DAYS : "defines exposure"
    WEIBULL_BASELINES ||--o{ CENSORED_COHORT_DAYS : "models cohort"

    ASSET_REGISTRY {
        string serial_number PK
        string platform_segment "Truck | Bus | Rail | Marine"
        string assembly_model
        date build_date
        date commission_date
        string manufacturing_plant
    }

    WARRANTY_CLAIMS {
        string claim_id PK
        string serial_number FK
        date failure_date
        string standardized_part_code
        string failure_mode_code
        float claim_cost_usd
    }

    CENSORED_COHORT_DAYS {
        string serial_number PK
        string cohort_key FK
        int days_to_event "failure_date or cutoff - commission_date"
        int event_indicator "1 = Failed | 0 = Right-Censored"
        date extraction_cutoff_date
    }

    WEIBULL_BASELINES {
        string cohort_key PK
        string platform_segment
        string standardized_part_code
        float beta_shape "Infant <1 | Random ~1 | Wearout >1"
        float eta_scale_days
        float b10_life_days
        int sample_size_n
        int failure_count_r
    }
```

### 2. End-to-End Automated ETL & Statistical Pipeline (`flowchart TD`)

The operational architecture replaced ad-hoc spreadsheet manipulation with a deterministic, four-stage pipeline integrating SQL hygiene, Alteryx workflow orchestration, embedded R statistical modeling, and AWS warehouse persistence:

```mermaid
flowchart TD
    %% High-Contrast Dark Mode Palette
    classDef legacy fill:#2d1f24,stroke:#f43f5e,stroke-width:1.5px,color:#ffe4e6,stroke-dasharray: 4 4
    classDef storage fill:#1e293b,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    classDef compute fill:#1e1b4b,stroke:#818cf8,stroke-width:1.5px,color:#eef2ff
    classDef stat fill:#14332b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef gate fill:#3b2611,stroke:#f59e0b,stroke-width:2px,color:#fef3c7

    subgraph LEGACY["Legacy Fragmented State (Replaced)"]
        direction LR
        L1["Disconnected Excel<br>& Access Trackers"]:::legacy
        L2["Manual Exports to<br>Minitab & ReliaSoft"]:::legacy
        L1 -. "High Latency &<br>Manual Censoring" .-> L2
    end

    subgraph INGEST["1. AWS Raw Landing & SQL Hygiene"]
        AWS_RAW[("AWS Raw Storage<br>(Build, Commission & Claim Feeds)")]:::storage
        SQL_CLEAN["SQL Extraction & Hygiene<br>(Deduplication, Part Code Mapping,<br>Serial-to-Platform Joins)"]:::compute
        AWS_RAW --> SQL_CLEAN
    end

    subgraph ALTERYX["2. Alteryx Orchestration & Calendar Censoring"]
        ALT_PIPE["Alteryx Workflow Engine<br>(Automated Cohort Segmentation)"]:::compute
        CENSOR{"Failure Recorded<br>(Before Cutoff Date)?"}:::gate
        FAIL_REC["Failed Unit (Event = 1)<br>Days = Failure Date - Commission Date"]:::compute
        SUSP_REC["Active Unit (Event = 0)<br>Right-Censored Days = Cutoff - Commission"]:::compute

        SQL_CLEAN --> ALT_PIPE
        ALT_PIPE --> CENSOR
        CENSOR -- "Yes" --> FAIL_REC
        CENSOR -- "No (Suspended)" --> SUSP_REC
    end

    subgraph R_ENGINE["3. Embedded R Reliability Modeling"]
        R_WEIBULL["Alteryx R Developer Tool<br>(Censored Weibull MLE &<br>Beta / Eta / B10 Extraction)"]:::stat
        BETA_CHK{"Shape Parameter<br>(Beta > 1.0 Wear-Out)?"}:::gate
        CAPA_ALERT["Engineering Escalation &<br>CAPA Root-Cause Trigger"]:::gate

        FAIL_REC --> R_WEIBULL
        SUSP_REC --> R_WEIBULL
        R_WEIBULL --> BETA_CHK
        BETA_CHK -- "Yes (Accelerating Wear)" --> CAPA_ALERT
    end

    subgraph WAREHOUSE["4. AWS Warranty Warehouse Output"]
        AWS_DW[("AWS Normalized Warranty Tables<br>(Censored Cohorts & Weibull Baselines)")]:::storage
        R_WEIBULL --> AWS_DW
        BETA_CHK -- "No (Monitor Baseline)" --> AWS_DW
    end
```

---

## Engineering Execution

### 1. SQL Data Cleaning & Schema Standardization
Before introducing statistical automation, raw build, shipment, and claim feeds landing in AWS required structural cleansing. I authored SQL extraction and transformation queries to:
* Deduplicate repeat warranty claim entries and reconcile orphan claim records against master serialized assembly tables.
* Map inconsistent legacy part numbers and free-text failure descriptions into standardized component and failure-mode taxonomies.
* Join serialized assemblies across transport segments (trucking, bus, rail, and marine) so downstream cohorts reflected homogeneous operating environments.

### 2. Alteryx Workflow Orchestration & Right-Censoring Logic
Using Alteryx during its initial deployment across the reliability group, I built modular, repeatable data-preparation workflows that automated cohort construction and time-to-failure calculation:
* **Calendar-Day Exposure Modeling:** Calculated exact time-in-service in calendar days from commissioning/build baseline dates to either the recorded failure date (for failed units) or a synchronized extraction cutoff date (for surviving field units).
* **Explicit Suspension Handling:** Assigned binary censoring indicators (`1` = uncensored failure, `0` = right-censored suspension) across every active serialized unit in a cohort, ensuring survival likelihood functions accounted for the entire fielded population rather than failure-only subsets.

### 3. Embedded R Weibull Baseline Modeling
Rather than exporting cleaned tables back out to Minitab or ReliaSoft, I utilized Alteryx's built-in **R developer tool** to execute statistical life-data modeling directly within the pipeline:
* **Automated Parameter Estimation:** Programmed R scripts to ingest segmented cohort vectors (`days_to_event`, `event_indicator`) and fit two-parameter Weibull distributions via Maximum Likelihood Estimation (MLE).
* **Failure Physics Classification ($\beta$, $\eta$, $B_{10}$):** Extracted baseline shape ($\beta$), scale ($\eta$), and $B_{10}$ life metrics (the calendar-day threshold at which 10% of a cohort is expected to fail). Separating regimes where $\beta < 1$ (infant mortality / manufacturing or installation escapes), $\beta \approx 1$ (random external overstress), and $\beta > 1$ (accelerating wear-out) enabled engineering teams to distinguish systemic design degradation from isolated production defects.

### 4. AWS Warehouse Persistence & Engineering Feedback Loop
The pipeline wrote both the normalized warranty tables and the computed Weibull baseline metrics directly back into AWS. By persisting standardized, analysis-ready tables in the warehouse, reliability and quality engineers gained a single source of truth to track cohort drift across model years and trigger targeted root-cause and CAPA investigations when shape parameters or early-life failure quantiles breached baseline thresholds.

---

## Systems Engineering Takeaways

* **Statistical Validity Depends on Upstream Data Architecture:** Accurate Weibull parameter estimation and $B_{10}$ forecasting are impossible if right-censored field populations are truncated or misaligned. Normalizing relational keys and exposure boundaries in SQL and Alteryx was the prerequisite that made automated statistical modeling trustworthy.
* **Eliminating Tool-Boundary Friction Multiplies Engineering Leverage:** Embedding R directly inside the Alteryx ETL workflow removed manual handoffs between data wrangling and statistical analysis—converting reliability modeling from a periodic, manual exercise into a repeatable systems capability.
* **Bridging Reliability Physics & Data Systems:** Combining industrial/reliability engineering fundamentals (censored survival analysis, hazard-rate interpretation via $\beta$) with automated cloud data warehousing establishes a transferable blueprint for closed-loop post-market surveillance across complex electromechanical systems.

---

[← Back to Portfolio Home](../index.md)