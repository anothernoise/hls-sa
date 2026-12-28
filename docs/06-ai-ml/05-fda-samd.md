# FDA SaMD & GMLP

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Determine when health software is a regulated medical device, applying the four clinical-decision-support criteria as FDA reads them after its January 2026 guidance.
- Distinguish the FDA pathways (510(k), De Novo, PMA) and the Health Canada route.
- Explain how AI devices manage change through a Predetermined Change Control Plan (PCCP), and what that demands of the MLOps pipeline.
- Name the quality-system obligations (QMSR, ISO 13485, MDSAP) that come with being a manufacturer.

## When software becomes a device

**Software as a Medical Device (SaMD)** is software intended for a medical purpose (diagnosis, treatment, prevention, mitigation of disease) that is not part of a hardware device. The **intended use**, as expressed in labelling, marketing and design, triggers regulation, not the technology. A tool that flags a possible stroke on a CT is a device; one that only stores and displays images generally is not.

This is the sibling of the [GxP](../03-compliance/02-gxp-part11.md) world: GxP governs how regulated systems are built and validated; device regulation governs whether the product itself may be marketed.

Two statutory exclusions matter most to architects, and FDA reissued its guidance on both in January 2026:

- **General wellness.** Low-risk products that support healthy living, including healthy-lifestyle software unrelated to disease.
- **Clinical decision support (CDS).** Software for clinicians is excluded from the device definition only if it meets **all four** criteria in section 520(o)(1)(E) of the FD&C Act:
  1. it does **not** acquire, process or analyse a medical image, a signal from an in vitro diagnostic, or a pattern or signal from a signal-acquisition system;
  2. it displays, analyses or prints medical information about a patient or other medical information;
  3. it supports or provides recommendations to a health care professional about prevention, diagnosis or treatment;
  4. it enables that professional to independently review the basis for the recommendations, so that they do not rely primarily on the software.

### What the January 2026 CDS guidance changed

FDA issued a revised final CDS guidance on 6 January 2026, superseding the 2022 version. As summarised by regulatory counsel (see Further reading):

- **Single recommendations.** The 2022 guidance read criterion 3 as requiring a list of options. FDA now says it will exercise *enforcement discretion* for software that gives one recommendation where only one is clinically appropriate, if the other criteria are met.
- **Time-critical use.** Time-criticality moved from criterion 3 to criterion 4: where a decision is urgent, the clinician may not be able to review the basis independently, so the software may fail criterion 4.
- **Transparency that is usable.** The information supporting criterion 4 should be prioritised for the decision, and recommendations should rest on well-understood and accepted sources such as guidelines and peer-reviewed literature.
- **Documentation tools.** Software that turns a clinician's own findings into a draft summary with a recommendation may fall under enforcement discretion when a clinician stays in the loop and the tool does not analyse the underlying image.
- **What it does not cover.** Patient- and caregiver-facing tools are outside this exclusion, and the guidance gives no AI-specific rules; counsel note that it leaves generative-AI tools unaddressed.

Enforcement discretion is a policy, not a statutory exclusion. It can be withdrawn, and it does not apply outside the United States.

### Worked example: is it a device?

| Product | C1: no image or signal analysis | C2: medical information | C3: recommends to a clinician | C4: basis independently reviewable | Likely status |
| --- | --- | --- | --- | --- | --- |
| Guideline reminder: "due for a statin", showing the inputs and the guideline | Yes | Yes | Yes | Yes | Non-device CDS |
| Machine-learned sepsis alert from vitals and labs, prompting immediate action | Yes | Yes | Yes | Doubtful: time-critical, and the model's basis is not reviewable at the bedside | Likely a device |
| Haemorrhage triage on head CT | **No** | n/a | n/a | n/a | Device (fails C1) |
| Tool that drafts a report impression from the radiologist's dictated findings | Yes (reads text, not pixels) | Yes | Yes | Yes, if sources are shown and the radiologist edits | Candidate for enforcement discretion |
| Patient-facing symptom checker | n/a | n/a | **No**: the user is not a clinician | n/a | Outside the CDS exclusion; assess under FDA's other digital-health policies |

The table is a first-pass screen for design reviews. The determination that counts is made with regulatory affairs, in writing, against the current guidance.

## FDA pathways

Devices are in class I, II or III by risk. The pathway depends on class and on whether a similar device is already on the market:

```mermaid
flowchart TB
  Q1{"Legally marketed predicate<br/>(substantially equivalent)?"} -->|"yes"| K510["510(k) clearance"]
  Q1 -->|"no"| Q2{"Risk level?"}
  Q2 -->|"low to moderate, novel"| DeNovo["De Novo: classified<br/>into class I or II"]
  Q2 -->|"high (class III)"| PMA["PMA: premarket approval"]
  DeNovo -.->|"becomes a predicate"| K510
```

| Pathway | For | Bar |
| --- | --- | --- |
| **510(k)** | A device **substantially equivalent** to a legally marketed predicate | Demonstrate equivalence in intended use and technological characteristics |
| **De Novo** | A **novel** device with no predicate, where general controls alone, or general and special controls, give reasonable assurance of safety and effectiveness | FDA classifies it into **class I or class II** and creates a classification regulation; later devices can cite it as a predicate |
| **PMA** | **High-risk (class III)** devices | Most rigorous: clinical evidence of safety and effectiveness |

On FDA's public list of AI-enabled devices (updated 9 December 2026), 1,647 of 1,709 entries carry a 510(k) number, 40 a De Novo number and 22 a PMA number. The practical consequence: most AI products are argued by comparison to a predicate, so the predicate's intended use bounds yours.

**Talk to FDA before choosing.** For a novel AI device the usual first step is a Pre-Submission under the [Q-Submission program](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/requests-feedback-and-meetings-medical-device-submissions-q-submission-program): written feedback or a meeting on the intended use, pathway, validation design and any planned PCCP before the evidence is generated. A device that offers more effective diagnosis or treatment of a life-threatening or irreversibly debilitating condition, and meets one further criterion (such as breakthrough technology or no cleared alternative), can request [Breakthrough Device designation](https://www.fda.gov/medical-devices/how-study-and-market-your-device/breakthrough-devices-program), which brings more interaction with FDA and prioritised review on the 510(k), De Novo or PMA route.

## GMLP: Good Machine Learning Practice

FDA, Health Canada and the UK MHRA published ten **Good Machine Learning Practice** guiding principles in October 2021; an IMDRF final document adopted ten principles internationally in January 2025. They cover multidisciplinary expertise across the product life cycle, good software-engineering and security practice, data representative of the intended population, training sets independent of test sets, sound reference standards, model design suited to the data and intended use, the performance of the human-AI team, testing under clinically relevant conditions, clear information for users, and monitoring of deployed models with managed retraining risk. Disciplined [MLOps](./04-mlops-governance.md) produces most of this evidence as a by-product.

FDA's draft guidance on lifecycle management and marketing submissions for AI-enabled device software functions (January 2025) describes what a submission should contain. It was still a draft on FDA's site in December 2026.

## Managing change: the PCCP

A cleared device normally needs a new submission for a significant change, and retraining a model can be one. A **Predetermined Change Control Plan** lets the manufacturer pre-specify the changes and have FDA review the plan inside the original submission; changes made in line with it then need no new submission. FDA's final guidance was announced in December 2024, and the version on FDA's site is dated August 2025. It applies to 510(k), De Novo and PMA submissions. A PCCP describes:

1. **The planned modifications**: what may change, for example retraining on data from new sites or supporting an additional scanner model.
2. **The modification protocol**: the methods to develop, validate and implement each change, which in practice means stated test data and acceptance criteria.
3. **An impact assessment** of those modifications on the device's safety and effectiveness.

**What a PCCP asks of the pipeline.** Consider a chest-radiograph triage device whose plan permits quarterly retraining:

| PCCP commitment | Pipeline control that honours it |
| --- | --- |
| Retraining data only from sites meeting stated quality criteria | Data-admission checks with recorded results per site |
| Locked test set never used in training | Access-controlled, hashed test set; lineage proves separation |
| New version must meet or exceed sensitivity and specificity bounds overall and per stated subgroup | Automated promotion gate that fails closed (see [MLOps](./04-mlops-governance.md)) |
| Users are told which version is running and what changed | Version in the result object and updated labelling on release |
| Changes outside the plan are not shipped under it | Change-control review that routes out-of-scope changes to a new submission |

**Trade-off.** A locked model is simplest to clear and will age. A PCCP keeps the model current but must be narrow enough to review and specific enough to test; a vague plan protects nothing. A change to the intended use is not something a change plan can carry (Health Canada's guidance says so explicitly), so decide early which improvements you expect and write the plan around them.

## The quality system comes with the product

Being a manufacturer means running a quality management system, a long-lead item.

- **United States.** FDA's Quality Management System Regulation (QMSR) took effect on 2 February 2026, revising 21 CFR Part 820 to incorporate ISO 13485:2016 by reference. An ISO 13485 certificate does not exempt a manufacturer from FDA inspection.
- **MDSAP.** The Medical Device Single Audit Program lets one audit serve several regulators: Australia, Brazil, Canada, Japan and the United States are members. It is voluntary for FDA purposes, and FDA may accept MDSAP reports in place of routine inspections.

Post-market duties (complaint handling, adverse-event reporting, performance monitoring) are set out in [Regulated AI artifacts](./07-regulated-ai-artifacts.md); premarket cybersecurity expectations in [threat-modeling clinical AI](./11-ai-security-threat-modeling.md).

## Health Canada

Canada classifies devices **Class I to IV** (I lowest risk, IV highest).

- **Medical Device Licence (MDL).** Manufacturers of Class II, III and IV devices need an MDL to import or sell their devices.
- **Medical Device Establishment Licence (MDEL).** Required for **Class I manufacturers** and for **importers and distributors of devices of all classes**. A Class I manufacturer that imports or distributes solely through an MDEL holder, and does not import or sell other companies' devices, is exempt. Manufacturers of Class II to IV devices that hold an MDL do not need an MDEL for their own devices; retailers and health care facilities are exempt. (Source: Health Canada guidance GUI-0016, issued 30 October 2026 and effective 1 December 2026.)
- **Quality system.** Class II to IV manufacturers must hold an ISO 13485 certificate issued under **MDSAP** to obtain and keep a licence, so for Canada MDSAP is effectively mandatory.
- **Machine learning.** Health Canada's pre-market guidance for machine-learning-enabled medical devices applies to Class II to IV applications. It accepts a PCCP with three parts (change description, change protocol, impact assessment), says a PCCP should not include changes to the device's medical conditions, purposes or uses, and asks that labelling state that the device uses machine learning.

For a product entering both markets, plan the FDA pathway and the Health Canada licence together and use one MDSAP audit for both. See [Regional compliance](../03-compliance/05-regional-compliance.md); the EU and UK regimes are compared in [the EU AI Act chapter](./06-eu-ai-act.md).

## Failure modes

- **Intended-use creep.** A sales deck that says "detects" turns a display tool into a device. Marketing claims are evidence of intended use.
- **Leaning on enforcement discretion as if it were law.** Policies change; record the guidance version your determination relied on.
- **Retraining outside the plan.** A well-meant model update shipped without change control is an unauthorised device modification.
- **Treating the predicate as a formality.** A predicate with a narrower indication narrows yours.
- **Starting the quality system late.** Design controls cannot be reconstructed after the fact.

## Lab

No hosted lab exists for this chapter; do this on paper.

1. Take three products you know (or: an ambient scribe that suggests diagnoses, a medication-interaction checker, a dermatology photo classifier for consumers). Screen each against the four CDS criteria using the table above and write one sentence justifying each cell.
2. For the one most clearly a device, name the likely pathway and what you would need to know about predicates.
3. Draft a one-page PCCP outline for it: two permitted modifications, the acceptance criteria for each, and one change you would deliberately leave out.
4. List the pipeline controls that would prove each commitment was kept.

## Design guidance

1. **Fix the intended use early and police it.** It determines device status, class, pathway and the evidence burden.
2. **Screen every clinician-facing feature against the four CDS criteria**, and record the result with the guidance version.
3. **Decide locked versus PCCP up front**, and build the promotion gate to enforce the plan.
4. **Engineer traceability**: version everything, log inputs and outputs, keep validation evidence (GMLP plus [21 CFR Part 11](../03-compliance/02-gxp-part11.md) discipline).
5. **Start the quality system early**: ISO 13485 and MDSAP are long-lead items.
6. **Plan multi-market from the start**; the artifacts overlap heavily (see [Regulated AI artifacts](./07-regulated-ai-artifacts.md)).

## Check yourself

1. What makes a piece of software a regulated medical device rather than a wellness or display tool?
2. State the four CDS criteria. Which one does an image-analysis tool fail, and which is most at risk for a time-critical alert?
3. What did the January 2026 CDS guidance change about single recommendations, and why is enforcement discretion weaker than an exclusion?
4. When would a device use De Novo instead of 510(k) or PMA, and into which classes can De Novo place it?
5. What are the three components of a PCCP, and name two pipeline controls that honour one?
6. In Canada, who needs an MDEL and who needs an MDL?

## Further reading

- [FDA: Software as a Medical Device (SaMD)](https://www.fda.gov/medical-devices/digital-health-center-excellence/software-medical-device-samd)
- [FDA guidance: Clinical Decision Support Software (January 2026)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) · [Covington: five takeaways from the revised CDS guidance](https://www.cov.com/en/news-and-insights/insights/2026/01/5-key-takeaways-from-fdas-revised-clinical-decision-support-cds-software-guidance) · [FDA guidance: General Wellness (January 2026)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/general-wellness-policy-low-risk-devices)
- [FDA: De Novo classification request](https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/de-novo-classification-request) · [510(k)](https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-notification-510k) · [PMA](https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-approval-pma)
- [FDA guidance: PCCP for AI-enabled device software functions](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence)
- [FDA draft guidance: AI-enabled device software functions, lifecycle management](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/artificial-intelligence-enabled-device-software-functions-lifecycle-management-and-marketing) · [Good Machine Learning Practice principles](https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles) · [FDA list of AI-enabled medical devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices)
- [FDA: QMSR frequently asked questions](https://www.fda.gov/medical-devices/quality-management-system-regulation-qmsr/quality-management-system-regulation-frequently-asked-questions) · [FDA: MDSAP](https://www.fda.gov/medical-devices/cdrh-international-affairs/medical-device-single-audit-program-mdsap)
- [Health Canada: medical devices](https://www.canada.ca/en/health-canada/services/drugs-health-products/medical-devices.html) · [MDEL guidance GUI-0016](https://www.canada.ca/en/health-canada/services/drugs-health-products/compliance-enforcement/establishment-licences/directives-guidance-documents-policies/guidance-medical-device-establishment-licensing-0016.html) · [Pre-market guidance for machine learning-enabled medical devices](https://www.canada.ca/en/health-canada/services/drugs-health-products/medical-devices/application-information/guidance-documents/pre-market-guidance-machine-learning-enabled-medical-devices.html)
