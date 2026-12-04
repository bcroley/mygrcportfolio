### Hi, I'm Braxton 👋

**GRC & technical risk professional** working in regulated financial-services and
enterprise environments. I sit where control frameworks meet real systems
mapping controls across **NIST CSF, CIS Controls, FFIEC, GLBA, PCI-DSS, SOX, and
NIST 800-53**, assessing inherent and residual risk, and making evidence
audit- and examination-ready. I care about compliance work that holds up under
scrutiny: real coverage numbers, cited claims, and tooling that refuses to guess.

I also build my own assessment tooling.

---

#### Governance angle

- The engine is a practical maturity and gap tool: it measures coverage against
  real framework denominators and flags functions with zero coverage instead of
  inflating a percentage.
- Every control mapping is validated before it enters a report, which is the
  evidence standard a governance lead needs when publishing KPIs or a
  remediation tracker.
- Inherent and residual scoring, plus structured findings, support issue intake,
  prioritization, and gap remediation.
- The optional AI narrative layer may only restate already verified facts. It
  does not decide a mapping or a risk score, which models responsible AI use
  inside a GRC workflow.
- This repo shows cybersecurity GRC depth (NIST CSF, control design, third-party
  risk). Pair it with the Data and AI Governance Playbook so the account also
  shows decision rights, stewardship, and responsible AI governance.

---

#### What I work on

- **Governance & control framework management** — maintaining control libraries and
  mapping controls across multiple frameworks so they stay consistent, traceable,
  and ready for audit or regulatory examination.
- **Inherent & residual risk assessment** — evaluating the design and operating
  effectiveness of controls, identifying gaps, and driving practical remediation.
- **Third-party & cloud risk** — vendor due diligence through SOC 1 / SOC 2 report
  analysis and security questionnaires, plus SaaS and cloud control review
  (including Entra ID integration).
- **Metrics & reporting** — KRIs, KPIs, and control-effectiveness dashboards in
  Power BI for management and risk committees.
- **Assessment tooling** — Python that validates control mappings against live
  authoritative catalogs instead of trusting hardcoded or remembered references.

---

#### 🔧 Featured project — Multi-Framework GRC Assessment Engine

```mermaid
graph LR
    A[GRC Leadership] --> B[Compliance Frameworks]
    A --> C[Risk Assessment]
    A --> D[Assessment Tooling & Automation]
    B --> E[HIPAA / NIST CSF 2.0 / SCF Crosswalk]
    B --> F[Multi-Framework Coverage Analysis]
    C --> G[5x5 Likelihood-Impact Scoring]
    D --> H[Python Pipeline + Live SCF API Validation]
```

A solo-built Python tool that assesses an organization's security and control
posture, validating **every control mapping in real time against the live Secure
Controls Framework (SCF) catalog** (1,468 controls) rather than a static reference.
The SCF crosswalk lets one assessment speak to multiple frameworks at once
the same problem I work daily when a single control has to satisfy FFIEC, PCI-DSS,
and NIST CSF simultaneously.

The design principle is refusal-to-guess:

- Validates every control ID against the live SCF API before it enters a report,
  and **halts the pipeline** rather than publish an unverified mapping.
- Reports **honest coverage** against real framework denominators it explicitly
  flags framework functions with zero coverage instead of inflating a percentage.
- Applies a consistent 5×5 inherent/residual risk-scoring model
  (Low / Medium / High / Critical) across every finding.
- Uses an AI narrative layer only to *restate already-verified facts* it never
  decides a control mapping or a risk score, and every AI drafted line carries
  provenance back to its source.

👉 **[grc-assessment-engine](./grc-assessment-engine)** — the engine plus a full
assessment run against a fictional scenario.

---

#### 🧭 How I think about this work

The through-line in everything here is **stating only what's true and labeling
everything else.** In assessment tooling that means the pipeline stops rather than
ship a mapping it couldn't verify. In a regulated environment it means evidence an
examiner can trace, coverage numbers that aren't inflated, and a clean line between
who remediates a control and who attests to it. For a discipline whose whole value
is trust, that rigor is the product.

---

#### 🛠️ Toolbox

**Frameworks:** `NIST CSF` · `CIS Controls` · `FFIEC` · `GLBA` · `PCI-DSS` · `SOX`
· `NIST 800-53 / RMF` · `ISO 27001` · `COBIT` · `HIPAA`

**Platforms & tools:** `Python` · `Power BI` · `GRC Archer` · `Drata` · `ServiceNow`
· `Azure / Entra ID` · `AWS` · `Microsoft Purview`

#### 📜 Certifications

AWS Cloud Practitioner · CompTIA Security+

---

📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/braxton-croley/)
