# Automated Catheter Actuation Test Method & Computer Vision Validation

**Domain:** Interventional Cardiac Ablation Catheter Reliability Engineering (Medtronic)  
**Architecture & Stack:** Python, OpenCV, Arduino Closed-Loop Servo Control, Serial Telemetry  
**Core Methodologies:** Non-Device Software Lifecycle Control (GAMP 5 / IEC 62304 Principles), Test Method Validation (TMV), Measurement System Analysis (Gage R&R)

### Engineering Impact & Outcomes

- Reduced Operator & Static-Setup Error: Replaced static manual angle/distance checks with closed-loop servo actuation paired with OpenCV kinematic measurement and mechanical settle dwells.
- Deterministic Fault Safety: Built state-machine guards (System_Init, Baseline_Zeroing, Actuation_Sweep, Safe_Return_Home, Fault_Abort) to halt drive output and log exceptions on serial timeouts, tracking loss, or over-travel.
- Validation-Ready Method Governance: Aligned bespoke Python/Arduino test software and TMV (IQ/OQ/PQ, reference calibration, and Gage R&R) with GAMP 5 and IEC 62304 principles.
---

## Executive Context

Mechanical reliability verification for steerable cardiac ablation catheters requires precisely characterizing distal tip deflection angles and reach distances across repeated handle actuation cycles. Historically, this verification relied on a manual, static measurement approach—rotating the catheter handle against fixed protractors or reference grids and visually estimating tip deflection. That legacy method introduced operator-dependent parallax error, slow cycle times across reliability sample sizes, and limited repeatability.

To modernize mechanical characterization, an automated Hardware-in-the-Loop (HIL) test fixture was developed using an Arduino-based closed-loop servo controller to actuate the catheter handle rotary mechanism, paired with a Python orchestration environment and OpenCV computer vision pipeline to capture video frames and compute real-time tip deflection angles and distances.

While a cross-functional colleague led initial electro-mechanical and software prototyping (servo fixture, camera rig, and baseline computer vision scripts), I owned formal **Test Method Development and Validation (TMV)** and **non-device software lifecycle compliance** under Medtronic Quality Management System (QMS) procedures aligned with GAMP 5 (Category 5 bespoke software) and IEC 62304 software lifecycle principles.

---

## Systems & Validation Architecture

### 1. Automated HIL Runtime Execution & Closed-Loop Servo State Machine (`stateDiagram-v2`)

To prevent silent metrology errors, uncalibrated measurements, or mechanical over-travel during automated testing, the test method was governed by a deterministic state machine coordinating Python, the closed-loop Arduino servo controller, and OpenCV:

```mermaid
stateDiagram-v2
    [*] --> System_Init

    state System_Init {
        [*] --> Serial_Handshake
        Serial_Handshake --> Camera_Cal_Check : Arduino ACK
        Camera_Cal_Check --> [*] : mm-per-px & Orthogonality Verified
    }

    System_Init --> Baseline_Zeroing : Hardware Ready
    System_Init --> Fault_Abort : Serial Timeout or Cal Out-of-Spec

    state Baseline_Zeroing {
        [*] --> Command_Home
        Command_Home --> Lock_Reference_Vector : Servo Closed-Loop Zero Confirmed
        Lock_Reference_Vector --> [*] : Base & Neutral Tip Origin Locked
    }

    Baseline_Zeroing --> Actuation_Sweep : Zero Origin Validated
    Baseline_Zeroing --> Fault_Abort : Fiducial Marker Not Detected

    state Actuation_Sweep {
        [*] --> Send_Servo_Target
        Send_Servo_Target --> Closed_Loop_Positioning : Target Angle Dispatched
        Closed_Loop_Positioning --> Mechanical_Settle : Servo Feedback Within Deadband
        Mechanical_Settle --> OpenCV_Kinematics : Dwell Complete
        OpenCV_Kinematics --> Append_Audit_Log : Angle (deg) & Reach (mm) Computed
        Append_Audit_Log --> Send_Servo_Target : Next Step in Sweep Profile
        Append_Audit_Log --> [*] : Sweep Profile Complete
    }

    Actuation_Sweep --> Safe_Return_Home : All Setpoints Logged
    Actuation_Sweep --> Fault_Abort : Servo Stall, Over-Travel, or Vision Loss

    state Safe_Return_Home {
        [*] --> Drive_Servo_Neutral
        Drive_Servo_Neutral --> Export_Immutable_Dataset : Home Position Verified
        Export_Immutable_Dataset --> [*] : CSV & Annotated Video Saved
    }

    state Fault_Abort {
        [*] --> Halt_PWM_Output
        Halt_PWM_Output --> Log_Exception_State : Safe State Enforced
        Log_Exception_State --> [*]
    }

    Safe_Return_Home --> [*]
    Fault_Abort --> [*]
```

### 2. Dual-Track Non-Device Software Lifecycle & TMV Governance (`flowchart TD`)

Transitioning an engineering prototype into a validated verification instrument required separating exploratory fixture prototyping from formal configuration-controlled software and Test Method Validation gates:

```mermaid
flowchart TD
    %% High-Contrast Dark Mode Palette
    classDef proto fill:#2d1f24,stroke:#f43f5e,stroke-width:1.5px,color:#ffe4e6,stroke-dasharray: 4 4
    classDef sw fill:#1e1b4b,stroke:#818cf8,stroke-width:1.5px,color:#eef2ff
    classDef tmv fill:#14332b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef gate fill:#3b2611,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
    classDef rel fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc

    subgraph PROTO["1. Exploratory Fixture Prototyping (Colleague-Led)"]
        P1["Servo Fixture, Camera Rig<br>& Initial OpenCV Script"]:::proto
    end

    subgraph SW_LIFE["2. Non-Device Software Controls (GAMP 5 / IEC 62304 Principles)"]
        URS["System & Software URS<br>(Actuation Range, Resolution & Safety Limits)"]:::sw
        SDS["Software Design & Interface Spec<br>(Python-to-Arduino Serial Protocol &<br>OpenCV Kinematic Math)"]:::sw
        CFG["Configuration Freeze & Code Review<br>(Version-Locked Scripts & Servo Soft-Limits)"]:::sw

        P1 -. "Design Inputs &<br>Feasibility Learnings" .-> URS
        URS --> SDS --> CFG
    end

    subgraph TMV_EXEC["3. Test Method Validation Execution (Ownership)"]
        IQ_OQ["IQ / OQ Protocol Execution<br>(Serial Handshake, Calibration Lock &<br>Boundary / Fault Injection Tests)"]:::tmv
        MSA["PQ & Measurement System Analysis<br>(Accuracy vs. Calibrated Angle Blocks &<br>Gage R&R Repeatability)"]:::tmv
        GATE{"Acceptance Criteria<br>(Accuracy & %GRR Met)?"}:::gate

        CFG --> IQ_OQ --> MSA --> GATE
        GATE -- "No (Deviation / Tuning)" --> SDS
    end

    subgraph RELEASE["4. Validated Method Release"]
        VSR["Approved TMV Report &<br>Released Test Method SOP"]:::rel
        GATE -- "Yes (Pass)" --> VSR
    end
```

---

## Engineering Execution

### 1. Non-Device Software Lifecycle Controls (GAMP 5 & IEC 62304 Principles)
Because the Python test executive, OpenCV metrology module, and Arduino closed-loop servo firmware generated data used to verify medical device reliability requirements, the suite was governed under Medtronic's non-device software quality procedures:
* **Requirements & Architecture Traceability:** Translated functional test needs into formal User Requirements (URS) and Software Design Specifications (SDS), explicitly defining serial command framing, closed-loop servo deadband tolerances, and kinematic calculation equations.
* **Hardware Protection & Soft-Limits:** Enforced firmware-level angular travel limits on the Arduino controller to prevent mechanical over-rotation of the catheter handle and internal pull-wire damage during fault states.
* **Configuration Freeze & Auditability:** Locked production script versions prior to validation execution and configured the Python runtime to export immutable timestamped CSV logs alongside annotated diagnostic video frames.

### 2. Optical Calibration & Computer Vision Metrology Controls
To ensure OpenCV angle and displacement calculations met metrology-grade rigor rather than behaving as uncalibrated image heuristics:
* **Spatial & Planar Calibration:** Established physical fixture controls guaranteeing camera-to-test-plane orthogonality and verified millimeter-per-pixel (`mm-per-px`) scaling factors against a calibrated physical target prior to each test sequence.
* **Dynamic Dwell & Kinematic Vector Lock:** Incorporated a deterministic mechanical settle dwell after the Arduino confirmed closed-loop servo arrival, eliminating catheter tip oscillation blur before locking the neutral shaft reference vector and computing distal tip deflection angle ($\theta$) and Euclidean reach ($d$).

### 3. Test Method Validation (TMV) & Measurement System Analysis
Authored and executed the formal TMV protocol spanning Installation/Operational Qualification (IQ/OQ) and Performance Qualification (PQ):
* **Accuracy & Linearity Verification:** Benchmarked OpenCV-derived angle and distance outputs against calibrated physical angle standards and reference fixtures across the full operating deflection envelope.
* **Repeatability & Reproducibility (Gage R&R):** Executed multi-trial, multi-setup Gage R&R studies to quantify fixture mounting variation and confirm %GRR satisfied acceptance thresholds for reliability design verification.
* **Negative & Fault-Injection Testing:** Verified safe system behavior under induced fault conditions—including mid-sweep serial disconnection, occluded tracking markers, and out-of-range angle commands—confirming immediate servo PWM halt and exception logging.

---

## Systems Engineering Takeaways

* **Separating Prototyping from Validation Accelerates Compliance:** Dividing responsibilities between rapid electro-mechanical prototyping and structured validation engineering allowed hardware iteration to move quickly while ensuring configuration freeze, safety interlocks, and statistical MSA gates were strictly met before formal testing.
* **Computer Vision Pipelines Must Be Validated as Metrology Instruments:** In medical device testing, an OpenCV script is functionally equivalent to a calibrated gauge; lighting stability, camera alignment, spatial scaling, and dynamic settle timing must be controlled and verified with the same rigor as physical fixtures.

---

[← Back to Portfolio Home](../index.md)