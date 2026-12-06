# Jeremy Benjamin Tuttle
**Medical Device Engineer | Systems & Quality Methods**  
Saint Paul, MN | [Download PDF CV (v3.0)](assets/docs/Jeremy_Tuttle_Medical_Device_Eng_Resume-v3.pdf) | [Web CV](cv/Jeremy_Tuttle_CV.md)

---

## Systems Engineering Philosophy
Complex hardware and regulated environments fail most often at **unverified interfaces**—between mechanical tolerances and electrical loads, between raw test data and statistical confidence, or between user needs and verification protocols. 

Trained in Industrial Engineering and hardened in Class II/III medical device R&D and manufacturing quality, I approach engineering problems through **design controls, requirements traceability, statistical modeling, and closed-loop root cause architecture**.

---

## Systems Architecture Trajectory (`Conflict → Method`)

```mermaid
timeline
    title Engineering Progression: Output Controls to Systems Architecture
    section Precision Manufacturing
        Heraeus Medical Components : Conflict — High-precision micro-component yield & process drift
                                   : Method — Statistical process control, tolerance stack-up & root-cause isolation           
	section Reliability
		Thermo King / Medtronic : Conflict — Design failure modes, test methods, and legacy data stacks
								: Method — Cloud-based analytics platforms (Alteryx, Snowflake), automated statistical pipelines and machine learning; DFMEA
    section Design Controls
	    Abbott / Boston Scientific : Conflict — Development lifecycle and the predicament of sustaining engineering (“the child is the parent of the adult”)
                                : Method — Requirements Management software, DFMEA <-> Fault Tree, test method design / development / validation
    section Active Implantable R&D & AI Governance
	    Boston Scientific 
: Conflict — The Age of AI (fast) and implantable hardware design (slow)
                                   : Method — Requirement tracing workflows defined for humans; gap-finding methods unleashed by machines
```

## Engineering Case Studies

* **[Case Study 01: Hybrid Requirements & Risk Architecture in Cognition Cockpit (CCP)](case-studies/01-cockpit-tracing.md)**  
  *End-to-end bidirectional traceability, DFMEA-driven gap discovery, and pre-verification orphan gating for integrating acquired technology onto a legacy stimulation platform (ISO 14708 / ISO 13485 / ISO 14971).*

* [**Case Study 02: Non-Product Software Validation (21 CFR Part 11)**](case-studies/02-part11-validation)
  *Risk-tiered validation architecture, audit trail verification, and unit-to-workflow test sequencing for laboratory analytical software (GAMP 5 / ISO 80002-2).*

* [**Case Study 03: Warranty Reliability Data Pipeline**](case-studies/03-warranty-pipeline)
  *Automated ETL and statistical reliability pipeline transitioning fragmented Excel/Access trackers into Alteryx, R, and SQL with censored Weibull modeling ($B_{10}$ life, $\beta$ shape parameters).*

* [**Case Study 04: Hardware-in-the-Loop (HIL) Automation** ](case-studies/04-HIL-method-validation)
  *Arduino/Python automated hardware test bench for reliability requirements, and test method validation.*

