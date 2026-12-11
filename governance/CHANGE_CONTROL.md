# Portfolio Configuration & Change Control Standard (`v3.6`)

**Document ID:** `GOV-CC-001`  
**Repository:** `stubborn-hypothesis/systems-portfolio`  
**Effective Baseline:** `v3.6` (December 2026)  
**Owner:** Jeremy Tuttle  

---

## 1. Purpose & Scope

This standard defines the configuration management, branch isolation, verification, and release tagging controls governing the `systems-portfolio` static site (`GitHub Pages` / Jekyll) and its source Markdown/HTML artifacts. Applying medical-device-inspired design and change control principles (`ISO 13485` / `GAMP 5` mindset) to a technical portfolio ensures every public artifact remains traceable, IP-safe, mobile-verified, and free of unreviewed regressions.

**Controlled Repository Assets:**
* **Landing & Navigation:** `index.md`, `_layouts/default.html`
* **Curriculum Vitae:** `cv/Jeremy_Tuttle_CV.md`
* **Technical Case Studies:**
  * `case-studies/01-cockpit-tracing.md` (Requirements & Risk Traceability)
  * `case-studies/02-part11-validation.md` (21 CFR Part 11 Automated Titration Validation)
  * `case-studies/03-warranty-pipeline.md` (Censored Weibull Warranty Reliability Pipeline)
  * `case-studies/04-hil-catheter-test-method.md` (HIL Catheter Actuation & OpenCV Test Method)
* **Governance & Repo Hygiene:** `governance/CHANGE_CONTROL.md`, `.gitignore`

---

## 2. Architecture & Rendering Governance

```mermaid
flowchart TD
    classDef author fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#eef2ff
    classDef gate fill:#3b2611,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
    classDef prod fill:#14332b,stroke:#34d399,stroke-width:2px,color:#ecfdf5

    EDIT["1. Authoring & Branch Isolation<br/>Obsidian Local Vault → Working Copy Feature Branch"]:::author
    DIFF["2. Pre-Commit Diff & IP Audit<br/>Line-by-Line Review · Secret/IP Scrub · Syntax Check"]:::gate
    MERGE["3. Mainline Integration & Tagging<br/>Merge to main · Conventional Commit · Annotated Tag"]:::gate
    BUILD["4. CI/CD Build & Live Verification<br/>GitHub Actions Pages Build → Mobile Safari Audit"]:::prod

    EDIT --> DIFF --> MERGE --> BUILD
```

### Critical Rendering Rules
1. **Layout Extension Integrity:** `_layouts/default.html` must maintain a strict `.html` extension (never `.html.md`) so Jekyll injects MathJax, Mermaid.js, and responsive card styling across all pages.
2. **HTML Block Handling:** Raw HTML components inside Markdown files (such as `<div class="tilt-stage">` in `index.md`) must remain unwrapped by triple backticks (` ``` `), whereas Mermaid diagrams must remain enclosed inside ` ```mermaid ` fences.
3. **MathJax & Kramdown Escaping:** Inline LaTeX reliability notation (`$B_{10}$`, `$\beta$`, `$\eta$`) must be verified post-deploy to ensure Kramdown underscores do not break MathJax rendering.

---

## 3. Change Classification & Branch Strategy

All modifications to `systems-portfolio` follow a **Graph $\rightarrow$ Git $\rightarrow$ Complete** lifecycle using isolated working branches merged into `main`:

| Change Class | Branch Prefix | Scope & Examples | Release Impact |
| :--- | :--- | :--- | :--- |
| **Major Milestone (`vX.0`)** | `feat/...` | Complete architectural overhaul, new portfolio structure, or full multi-study publication | Major tag increment |
| **Minor Feature (`v3.X`)** | `feat/...` or `docs/...` | New case study, CV architecture diagram, governance SOP, or interactive UI component | Minor tag increment (`v3.0` $\rightarrow$ `v3.6`) |
| **Patch / Hotfix** | `fix/...` or `chore/...` | Mermaid/MathJax rendering fix, CSS adjustment, broken link repair, or scratch-file cleanup | Patch commit on `main` (tagged at milestone) |

### Branch Lifecycle Protocol
1. Create and checkout a descriptive branch from `main` in Working Copy before editing (`feat/...`, `fix/...`, `docs/...`, `chore/...`).
2. Stage and commit changes using **Conventional Commits** (`feat(scope): ...`, `fix(scope): ...`, `docs(scope): ...`, `chore(scope): ...`).
3. Switch to `main`, merge the feature branch, delete the merged local/remote feature branch to prevent branch sprawl, and push `main` to `origin`.

---

## 4. Pre-Commit & Pre-Release Verification Checklist

No branch may be merged into `main` or tagged for release until all five gates pass:

* [ ] **IP & Confidentiality Gate:** Confirm zero proprietary part numbers, internal document IDs, confidential test thresholds, or customer-restricted details appear in text or diagrams.
* [ ] **Repository Hygiene Gate:** Confirm no scratch notes (e.g., `Notepad.md`), `.obsidian/` workspace state, or duplicate `.html.md` files are staged in the Working Copy diff.
* [ ] **Syntax & Link Gate:** Confirm all relative links (`./case-studies/...`, `../cv/...`) resolve properly and `_layouts/default.html` contains clean script/style syntax without Markdown auto-linking corruption.
* [ ] **Build Pipeline Gate:** Confirm the `pages build and deployment` workflow on `main` completes with a green checkmark in GitHub Actions.
* [ ] **Live Mobile Render Gate:** Hard-refresh `https://stubborn-hypothesis.github.io/systems-portfolio/` on mobile Safari to verify Mermaid diagrams, MathJax formulas, and responsive card layouts render cleanly without horizontal clipping.

---
## 5. Baseline Release History

| Release Tag | Commit / Date | Milestone Summary | Key Deliverables |
| :--- | :--- | :--- | :--- |
| **`v3.4`** | `8790989` (12/6/26) | Case Study 03 Published | Automated SQL/Alteryx/R/AWS censored Weibull warranty reliability pipeline (`03-warranty-pipeline.md`) |
| **`v3.5`** | `687df79` (12/6/26) | Case Study 04 Published | Closed-loop Arduino/OpenCV catheter actuation HIL test method (`04-hil-catheter-test-method.md`) |
| **`v3.6`** | `26c17a7` (12/8/26) | Rendering Layout Baseline | Initial Mermaid and MathJax HTML layout support (`_layouts/default.html`) |
| **`v3.7`** | `e10ee6f` (12/8/26) | Layout Extension Fix | Removed `.md` extension from `_layouts/default.html` so Jekyll recognizes the HTML layout |
| **`v3.8`** | `9f9e595` (12/10/26) | Mermaid Selector & Card Styling | Updated Mermaid block selector and styled diagram containers (`7529a04` followed with `.md` style link cleanup) |
| **`v3.9`** | `HEAD` / `main` (12/11/26) | Landing Page Tilt Grid | Updated `index.md` progression graph and longitudinal/latitudinal tilt behavior |
| **`v3.10`** *(next)* | Upon merge to `main` | Governance & Change Control | Formalized `governance/CHANGE_CONTROL.md` (`GOV-CC-001`) documenting repository configuration and release controls |


