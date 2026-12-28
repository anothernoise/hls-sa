# Glossary

## BCMA
Barcode Medication Administration — an automated, independent check at the point of care that scans and cross-verifies a medication against the order before administration, closing the gap a human reading small print under time pressure can miss. See [Failure-mode case studies](docs/10-sa-craft/05-failure-mode-case-studies.md).

## ADR
Architecture Decision Record — a short, versioned document capturing one significant architectural decision: its context, the options considered, the choice made, and the consequences. SAs keep ADRs in `docs/adr/` next to the code so future engineers know *why*, not just *what*. Ref: [Documenting architecture decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

## ADT
Admission/Discharge/Transfer — the class of HL7v2 messages describing patient-movement events in a hospital (ADT^A01 admit, ADT^A02 transfer, ADT^A03 discharge). ADT feeds are the operational backbone of real-time clinical integration. Ref: [HL7 v2](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185).

## BAA
Business Associate Agreement — the HIPAA-required contract between a covered entity and any vendor (a "business associate") that creates, receives, maintains, or transmits PHI on its behalf. Cloud providers, Databricks, and Snowflake all sign BAAs; minimizing the number of vendors that touch PHI shrinks the "BAA surface." Ref: [HHS — Business Associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html).

## BioNeMo
NVIDIA's generative-AI platform for drug discovery and computational biology — protein structure prediction, molecular generation, and other biopharma models. Ref: [NVIDIA BioNeMo](https://www.nvidia.com/en-us/clara/bionemo/).

## Bulk Data
The FHIR `$export` operation that asynchronously exports many resources as NDJSON to object storage, bypassing per-resource REST overhead. It is the standard way to feed analytics, lakehouses, and ML training from a FHIR server. Ref: [FHIR Bulk Data Access](https://hl7.org/fhir/uv/bulkdata/).

## C4 model
A hierarchical diagramming approach (Context → Container → Component → Code) for describing software architecture at increasing zoom. SAs work primarily at Level 1 (Context) and Level 2 (Container). Ref: [c4model.com](https://c4model.com/).

## CA Baseline
The FHIR Canadian Baseline — the set of base FHIR profiles for Canada (the rough analogue of US Core), published by HL7 Canada's FHIR Implementation Work Group to improve interoperability across provinces and territories. Ref: [HL7 Canada — CA Baseline](https://github.com/HL7-Canada/ca-baseline). See [FHIR profiles & regulation: US & Canada](docs/02-interoperability/06-fhir-profiles-us-ca.md).
## CAQH
Council for Affordable Quality Healthcare — a non-profit that maintains shared provider-credentialing data and operating standards used by payers. Ref: [caqh.org](https://www.caqh.org/).

## CCPA
California Consumer Privacy Act (as amended by the CPRA) — California's broad consumer-privacy law, which can apply to health data that falls outside HIPAA's scope. Ref: [California Privacy Protection Agency](https://cppa.ca.gov/).

## CDS Hooks
A standard for embedding Clinical Decision Support into EHR workflows: the EHR fires a "hook" at a clinical event (e.g. `patient-view`) and a service returns cards (advice, links, or actions) shown to the clinician. Ref: [cds-hooks.org](https://cds-hooks.org/).

## Claims adjudication
The real-time process a payer/PBM runs on a submitted claim — checking eligibility, applying formulary and pricing rules, running drug-utilization review, and computing the patient and plan responsibility — typically completing in under two seconds for pharmacy claims. Ref: [NCPDP](https://ncpdp.org/).

## Clara
NVIDIA's healthcare platform brand spanning its imaging, genomics (Parabricks), and medical-device (Holoscan) SDKs. Ref: [NVIDIA Clara](https://www.nvidia.com/en-us/clara/).

## CMS
Centers for Medicare & Medicaid Services — the US federal agency administering Medicare and Medicaid whose Interoperability and Patient Access rules are a primary driver of FHIR adoption. Ref: [cms.gov interoperability](https://www.cms.gov/priorities/key-initiatives/burden-reduction/interoperability).

## Covered entity
Under HIPAA, a health plan, healthcare clearinghouse, or healthcare provider that electronically transmits health information for covered transactions. Ref: [HHS — Covered Entities](https://www.hhs.gov/hipaa/for-professionals/covered-entities/index.html).

## Cures Act
The 21st Century Cures Act — US law that, among other things, prohibits "information blocking" and underpins ONC's API and interoperability requirements. Ref: [ONC — Cures Act](https://www.healthit.gov/topic/oncs-cures-act-final-rule).

## DICOM
Digital Imaging and Communications in Medicine — the standard for representing, storing, and transmitting medical images plus rich metadata (patient, study, acquisition). Ref: [dicomstandard.org](https://www.dicomstandard.org/).

## DICOMweb
DICOM's web-native RESTful transport (DICOM Part 18): STOW-RS (store), QIDO-RS (query metadata), WADO-RS (retrieve pixels). The right choice for cloud and browser-based imaging. Ref: [DICOMweb](https://www.dicomstandard.org/using/dicomweb).

## DUR
Drug Utilization Review — the safety checks a PBM applies during pharmacy claims adjudication (drug interactions, duplicate therapy, dosing, allergies) before approving a claim. Ref: [CMS — Drug Utilization Review](https://www.medicaid.gov/medicaid/prescription-drugs/drug-utilization-review/index.html).

## De Novo
The FDA premarket pathway for a novel low-to-moderate-risk device that has no predicate; it creates a new device classification. Ref: [FDA — De Novo](https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/de-novo-classification-request).

## EHDS
European Health Data Space — an EU regulation (entered into force March 2025; implementing acts due ~2027; first primary-use categories ~2029) creating a common framework for primary use (patient access/portability) and secondary use (research, policy) of health data, using FHIR-based exchange. Ref: [EHDS](https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space-regulation-ehds_en).

## FAVES
The quality frame ONC introduced with HTI-1 for decision-support/AI tools in certified health IT: Fair, Appropriate, Valid, Effective, and Safe. HTI-1 paired it with mandatory "source attribute" disclosure; the HTI-5 final rule (effective 28 December 2026) removed that requirement, so FAVES is now a voluntary yardstick rather than a certification obligation. Ref: [HTI-5 final rule](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity).

## HTI-1
ONC's Health Data, Technology, and Interoperability final rule of 2023 (certified-health-IT compliance from 1 January 2025). It introduced Predictive Decision Support Intervention transparency (source attributes, FAVES, intervention risk management) and updated information blocking. Its source-attribute and risk-management requirements were removed by HTI-5 in 2026. Ref: [ONC — HTI-1](https://www.healthit.gov/topic/laws-regulation-and-policy/health-data-technology-and-interoperability-certification-program).

## Predictive DSI
Predictive Decision Support Intervention — ONC's term (HTI-1) for a model in certified health IT that produces a prediction, classification, or recommendation. HTI-1 required source-attribute disclosure and intervention risk management for these; HTI-5 (effective 28 December 2026) removed both requirements. Ref: [HTI-5 final rule](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity).


## HTI-5
ONC's deregulatory final rule published 28 October 2026 and effective 28 December 2026. It removes 14 certification criteria and revises 7, including removal of the Decision Support Intervention source-attribute ("model card") and risk-management requirements that HTI-1 introduced; the information-blocking changes it had proposed were not finalized. Ref: [Federal Register — HTI-5](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity).
## EHR
Electronic Health Record — the system of record clinicians use to manage patient records (Epic, Oracle Health/Cerner, MEDITECH). Modern EHRs expose FHIR APIs but still emit HL7v2. Ref: [HealthIT.gov — EHR](https://www.healthit.gov/faq/what-electronic-health-record-ehr).

## EMR
Electronic Medical Record — the records within a single practice; often used interchangeably with EHR, though EHR implies cross-provider sharing.

## ePHI
Electronic Protected Health Information — PHI in electronic form; the specific focus of the HIPAA Security Rule. See PHI.

## Expert Determination
One of two HIPAA de-identification methods: a qualified statistician documents that the re-identification risk is very small, allowing more useful detail to be retained than Safe Harbor. Ref: [HHS — De-identification](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html).

## FHIR
Fast Healthcare Interoperability Resources — an HL7 standard for representing and exchanging health data as resources via a RESTful HTTP API. FHIR R4 (2019) is the current normative release and underpins modern interoperability mandates in the US and Canada. Ref: [hl7.org/fhir](https://hl7.org/fhir/).

## FHIRPath
A path-based expression language for navigating and extracting values from FHIR resources; the basis for defining columns in SQL-on-FHIR ViewDefinitions. Ref: [FHIRPath](https://hl7.org/fhirpath/).

## Formulary
A payer's or PBM's list of covered drugs, organized into tiers that determine coverage and patient cost-share; formulary rules are applied during claims adjudication. Ref: [NCPDP Formulary & Benefit standard](https://ncpdp.org/).

## intended use statement
The document naming a clinical AI model's target population, intended user, output form, and explicit out-of-scope uses — the anchor that every other regulated-AI artifact (risk file, validation plan, PCCP) derives its scope from. See [Regulated AI artifacts](docs/06-ai-ml/07-regulated-ai-artifacts.md).

## risk file
An ISO 14971-style hazard log (hazard, severity/probability, control measure, residual-risk acceptability) adapted for AI-specific failure modes like distribution shift, subgroup underperformance, and automation bias. Ref: [ISO 14971](https://www.iso.org/standard/72704.html). See [Regulated AI artifacts](docs/06-ai-ml/07-regulated-ai-artifacts.md).

## DS4P
Data Segmentation for Privacy — an HL7 implementation guide providing standard metadata tags (confidentiality/sensitivity codes, obligation/refrain policies) attached to a C-CDA or FHIR resource, so segmented data can be consistently enforced across organizations instead of each inventing its own tagging scheme. Ref: [HL7 DS4P](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=354). See [Consent management architecture](docs/03-compliance/09-consent-management-architecture.md).

## GAMP 5
Good Automated Manufacturing Practice (ISPE) — the risk-based framework for validating computerized systems in regulated life science; the Second Edition (2022) embraces Agile, cloud, and the FDA's CSA approach. Ref: [ISPE GAMP 5](https://ispe.org/publications/guidance-documents/gamp-5-guide-2nd-edition).

## GDPR
General Data Protection Regulation — the EU's economy-wide data-protection law. Health data is a "special category" under Article 9, requiring both an Article 6 lawful basis and an Article 9 condition to process. Ref: [gdpr-info.eu](https://gdpr-info.eu/).

## NIST AI RMF
The NIST AI Risk Management Framework (AI 100-1, 2023) — organizes AI risk work into four functions: Govern, Map, Measure, Manage. Its Generative AI Profile (AI 600-1, July 2024) layers GenAI-specific risks (confabulation, information integrity, data privacy, harmful bias) on top. NIST released a draft 2.0 update for comment on 9 December 2026; 1.0 remains the published version. Ref: [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework). See [AI risk & mitigation](docs/06-ai-ml/08-ai-risk-mitigation.md).

## proxy bias
Bias introduced through the choice of target variable rather than the algorithm — the model faithfully predicts a measurable stand-in that diverges from the thing actually cared about, differently across subgroups. The landmark case (Obermeyer et al., Science 2019) used health care cost as a proxy for health need, understating illness in Black patients. See [AI risk & mitigation](docs/06-ai-ml/08-ai-risk-mitigation.md).

## confabulation
The NIST AI 600-1 term for a generative model producing fluent, confident, fabricated content — more dangerous in clinical settings than an obviously broken output because it passes casual review. Mitigated structurally by grounding and provenance citation, not by prompt instructions.

## automation bias
The failure mode where a clinician defers to a model's output even when it is wrong; mitigated by surfacing confidence and rationale, human-factors testing, and avoiding single-number outputs presented as verdicts.

## model calibration
Whether a model's predicted probabilities match observed event frequencies — distinct from discrimination (AUROC, the ability to rank). A clinical risk score can discriminate well and still be dangerously miscalibrated, since clinicians act on the number itself. See [Machine learning on clinical data](docs/06-ai-ml/09-clinical-predictive-modeling.md).

## silent mode
Also "shadow mode" — running a clinical model on live, prospective data in the production pipeline while hiding its output from clinicians, to measure real-world performance before it can influence care. See [Machine learning on clinical data](docs/06-ai-ml/09-clinical-predictive-modeling.md).

## label leakage
A feature that encodes the outcome and would not be available (with that value) at actual prediction time — e.g. a discharge disposition or post-diagnosis medication order. Produces excellent development performance and useless deployment performance; the dominant silent failure in clinical ML.

## TRIPOD+AI
The reporting guideline for clinical prediction models using regression or machine learning (BMJ, April 2024), superseding TRIPOD 2015 — useful as a completeness checklist even for internal models. Ref: [TRIPOD+AI](https://www.bmj.com/content/385/bmj-2023-078378).

## threat modeling
A structured method for finding how a system can be attacked: define assets, draw a data-flow diagram with trust boundaries, enumerate threats (e.g. with STRIDE), rate them, choose mitigations, and re-run on change. For clinical AI it adds ML-specific assets (training data, weights, prompts, tool permissions), boundaries, and a patient-harm impact axis. See [AI security foundations](docs/06-ai-ml/11-ai-security-threat-modeling.md).

## trust boundary
A line in a data-flow diagram where data crosses between components with different levels of trust. The AI-specific one is where untrusted content (a referral letter, a retrieved document) meets a component that interprets it — the basis of indirect prompt injection. See [AI security foundations](docs/06-ai-ml/11-ai-security-threat-modeling.md).

## indirect prompt injection
An attack where malicious instructions are embedded in content a model later reads — a scanned referral letter, a clinical note, a web page — rather than typed by the user. Mitigated architecturally (treat retrieved content as data; authorize tool calls as the end user), not by prompt wording alone. See [AI security foundations](docs/06-ai-ml/11-ai-security-threat-modeling.md).

## evasion attack
An adversarial-ML attack that perturbs an input (an image, signal, or text) at inference time so a model misclassifies it, without altering the model. One of the three predictive-AI attack classes in NIST AI 100-2, alongside poisoning and privacy attacks.

## data poisoning
An attack that corrupts training or retrieval data so a model learns or returns attacker-chosen behavior, including hidden backdoors. Provenance and an immutable raw data layer are core controls. See [AI security foundations](docs/06-ai-ml/11-ai-security-threat-modeling.md).

## OWASP Top 10 for LLM Applications
OWASP's ranked list of the most critical LLM-application risks — prompt injection, sensitive information disclosure, supply chain, poisoning, improper output handling, excessive agency and others. The 2026 edition (August 2026) re-ranked and renamed entries from the 2025 list, so cite the edition with any ID. Ref: [OWASP GenAI — LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/). See [AI security foundations](docs/06-ai-ml/11-ai-security-threat-modeling.md).

## OWASP Top 10 for Agentic Applications
OWASP's companion list (December 2025, ASI01–ASI10) for systems where a model plans, holds tools, keeps memory or talks to other agents — goal hijack, tool misuse, identity and privilege abuse, memory poisoning and more. Ref: [OWASP GenAI](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/). See [AI security foundations](docs/06-ai-ml/11-ai-security-threat-modeling.md).

## NIST AI 100-2
NIST's adversarial machine learning taxonomy and terminology of attacks and mitigations (2025 edition), classifying attacks by system type, lifecycle stage, attacker goal, capability, and knowledge. Ref: [NIST AI 100-2e2025](https://csrc.nist.gov/news/2025/nist-ai-100-2-adversarial-machine-learning-taxonom).

## MITRE ATLAS
MITRE's ATT&CK-style knowledge base of adversary tactics, techniques, and real-world case studies for AI systems. Unrelated to the OHDSI "ATLAS" cohort tool used elsewhere in this book — always written "MITRE ATLAS" in full. Ref: [MITRE ATLAS](https://atlas.mitre.org/).

## GMLP
Good Machine Learning Practice — guiding principles (FDA, Health Canada, UK MHRA) for developing safe, effective AI/ML medical devices; they map closely onto disciplined MLOps. Ref: [FDA — GMLP](https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles).

## GxP
The family of FDA/EMA "Good Practice" quality regulations (GMP, GLP, GCP, GDP) governing regulated pharma, lab, clinical, and distribution processes; the dominant compliance lens in pharma/biotech. Ref: [FDA — Good Manufacturing Practices](https://www.fda.gov/drugs/pharmaceutical-quality-resources/current-good-manufacturing-practice-cgmp-regulations).

## HAPI FHIR
An open-source Java FHIR server and client library widely used for development, testing, and self-hosted FHIR deployments; its public sandbox is handy for learning. Ref: [hapifhir.io](https://hapifhir.io/).

## Health Canada
Canada's federal health regulator; among other roles it licenses medical devices (Class I–IV) and requires MDSAP certification for Class II–IV device licences. Ref: [Health Canada — Medical Devices](https://www.canada.ca/en/health-canada/services/drugs-health-products/medical-devices.html).

## health lake
An ambiguous industry term meaning either (a) a managed, FHIR-normalizing PaaS service (AWS HealthLake, Azure Health Data Services, GCP Healthcare API) or (b) the broader general-purpose lakehouse that also absorbs imaging, genomics, and claims — in practice a real platform builds both, with (a) feeding (b) via Bulk `$export`. See [Building a health data lake & lakehouse](docs/05-data-platforms/08-building-health-lakehouse.md).

## HealthLake
AWS's managed FHIR R4 data store — REST API, Bulk Data export, SMART on FHIR, and integrated analytics; HIPAA-eligible. Ref: [AWS HealthLake](https://aws.amazon.com/healthlake/).

## HealthOmics
AWS's managed genomics service: sequence and reference stores plus a workflow engine (Nextflow/WDL/CWL) with built-in provenance. Its variant and annotation stores have been closed to new customers since 7 November 2025; AWS points new builds to S3 Tables (managed Apache Iceberg). Ref: [AWS HealthOmics](https://aws.amazon.com/healthomics/) · [variant store availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html).

## RLS
Record Locator Service — the core component of a federated HIE: an index answering "which participants likely hold data on this patient" via patient matching, without the HIE storing any clinical data itself. See [HIE architecture](docs/08-integration/06-hie-architecture.md).

## Carequality
A US trust framework connecting many HIEs and vendor networks under common technical and legal requirements. It predates TEFCA and is a separate framework, not itself a QHIN. Ref: [Carequality](https://carequality.org/). See [HIE architecture](docs/08-integration/06-hie-architecture.md).

## CommonWell Health Alliance
An EHR-vendor-driven health information network enabling patient lookup and record retrieval across participating vendors' installed bases. Ref: [CommonWell](https://www.commonwellalliance.org/). See [HIE architecture](docs/08-integration/06-hie-architecture.md).

## DURSA
Data Use and Reciprocal Support Agreement — the pattern of legal agreement (used by networks like eHealth Exchange) that HIE participants sign, covering permitted purpose of use, minimum-necessary access, and liability.

## HIE
Health Information Exchange — a network that enables sharing of patient records between healthcare organisations (e.g. CommonWell, Carequality). Ref: [HealthIT.gov — HIE](https://www.healthit.gov/topic/health-it-and-health-information-exchange-basics/what-hie).

## HIPAA
Health Insurance Portability and Accountability Act — the US federal law (1996) establishing the Privacy, Security, and Breach Notification Rules for protecting PHI. It sets a federal floor that state and sectoral laws can exceed. Ref: [HHS — HIPAA](https://www.hhs.gov/hipaa/index.html).

## HITECH
Health Information Technology for Economic and Clinical Health Act (2009) — strengthened HIPAA enforcement and breach-notification requirements and incentivized EHR adoption. Ref: [HHS — HITECH](https://www.hhs.gov/hipaa/for-professionals/special-topics/hitech-act-enforcement-interim-final-rule/index.html).

## inherited control
A HITRUST control satisfied by a cloud provider's own certification rather than independently re-evidenced — valid only if you can point to the provider's specific certification section and have actually configured (not merely enabled the option for) anything on your side of the shared-responsibility line. See [HITRUST evidence pack lab](docs/03-compliance/08-hitrust-evidence-lab.md).

## HITRUST
A certifiable security framework (HITRUST CSF) that harmonises HIPAA, NIST, ISO 27001, and others into one auditable control set, with tiered assessments (e1, i1, r2). Often a precondition for selling to health systems. Ref: [HITRUST](https://hitrustalliance.net/).

## HL7
Health Level Seven International — the standards-development organisation behind HL7v2, FHIR, and C-CDA. Ref: [hl7.org](https://www.hl7.org/).

## HL7v2
HL7 Version 2 — the pipe-delimited, segment-based messaging standard (since 1987) still dominant for real-time clinical event feeds; transported over MLLP. Ref: [HL7 v2](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185).

## Holoscan
NVIDIA's platform for real-time, low-latency edge AI on streaming medical-device data (surgical video, ultrasound, endoscopy). Ref: [NVIDIA Holoscan](https://www.nvidia.com/en-us/clara/holoscan/).

## IaC
Infrastructure as Code — provisioning infrastructure from declarative configuration (Terraform, AWS CDK, Pulumi) rather than manual console steps; the basis for provable, uniform compliance controls. Ref: [Terraform](https://developer.hashicorp.com/terraform).

## ICD-10-CM
International Classification of Diseases, 10th Revision, Clinical Modification — the US diagnosis coding standard for billing and claims (the US has not yet adopted ICD-11). Ref: [CDC — ICD-10-CM](https://www.cdc.gov/nchs/icd/icd-10-cm.htm).

## Implementation Guide
A FHIR specification (IG) that constrains base FHIR for a use case — required fields, code systems, must-support elements (e.g. US Core, CA Baseline, SMART on FHIR, Da Vinci). Ref: [FHIR IG registry](https://fhir.org/guides/registry/).

## Information Blocking
A practice, prohibited under the 21st Century Cures Act, that is likely to interfere with the access, exchange, or use of electronic health information. Ref: [ONC — Information Blocking](https://www.healthit.gov/topic/information-blocking).

## IPS
International Patient Summary — an ISO/HL7 standardized minimal set of essential health data for unplanned/cross-border care; the basis for national summaries like Canada's PS-CA. Ref: [HL7 IPS](https://hl7.org/fhir/uv/ips/).

## AI governance committee
The body — increasingly standard at health systems — that reviews clinical AI before deployment, typically requiring an intended use statement, validation and subgroup evidence, and a monitoring plan. Distinct from the IRB (research) and the privacy office (regulatory compliance). See [Ethics in health informatics & AI](docs/03-compliance/10-informatics-ethics.md).

## accountability gap
The problem that when a model contributes to a bad clinical outcome, responsibility is genuinely unclear between developer, deploying institution, and the clinician who accepted the recommendation — defaulting to nobody unless assigned deliberately during design. See [Ethics in health informatics & AI](docs/03-compliance/10-informatics-ethics.md).

## IRB
Institutional Review Board — a committee that reviews research involving human subjects for ethics, informed consent, and privacy. Ref: [FDA — IRBs](https://www.fda.gov/about-fda/center-drug-evaluation-and-research-cder/institutional-review-boards-irbs-and-protection-human-subjects-clinical-trials).

## LIMS
Laboratory Information Management System — the research/manufacturing counterpart to a LIS, used in pharma R&D, biotech, and QC labs; falls under GxP/21 CFR Part 11 rather than CLIA/CAP. See [LIS architecture](docs/08-integration/05-lis-architecture.md) for the LIS-vs-LIMS distinction.

## LIS
Laboratory Information System — the clinical-diagnostic-lab counterpart to a LIMS: manages order-to-result workflow for patient specimens (accessioning, instrument interfacing, result release) under CLIA/CAP regulation, with results flowing into the EHR. See [LIS architecture](docs/08-integration/05-lis-architecture.md).

## CLIA
Clinical Laboratory Improvement Amendments — the US federal regulation setting quality, personnel, and proficiency-testing requirements for any lab testing human specimens; the compliance floor for a clinical LIS. Ref: [CMS — CLIA](https://www.cms.gov/regulations-and-guidance/legislation/clia).

## CAP accreditation
College of American Pathologists accreditation — a voluntary but widely expected/required lab accreditation that audits beyond the CLIA minimum. Ref: [CAP accreditation](https://www.cap.org/laboratory-improvement/accreditation).

## critical value
A lab result (e.g. dangerously abnormal potassium or glucose) requiring immediate, acknowledged notification to a clinician — designed as a positive-acknowledgment workflow, not a fire-and-forget message, to avoid becoming another source of alert fatigue.

## ASTM/CLSI LIS2-A2
A common protocol standard at the instrument-to-LIS/middleware boundary in clinical labs, distinct from HL7v2 (which typically governs the LIS-to-EHR boundary); many analyzer vendors require a per-instrument protocol-translating driver rather than speaking HL7v2 natively.

## LOINC
Logical Observation Identifiers Names and Codes — the standard vocabulary for lab tests, vital signs, and clinical observations; used in FHIR `Observation.code`. Ref: [loinc.org](https://loinc.org/).

## MADR
Markdown Architectural Decision Records — a lightweight, structured Markdown format for ADRs stored in version control. Ref: [adr.github.io/madr](https://adr.github.io/madr/).

## MDSAP
Medical Device Single Audit Program — one ISO 13485 quality-system audit recognized by Canada, the US, Australia, Brazil, and Japan; required for Health Canada Class II–IV device licences. Ref: [FDA — MDSAP](https://www.fda.gov/medical-devices/cdrh-international-programs/medical-device-single-audit-program-mdsap).

## data lineage
The map of transformations a dataset or column goes through across systems — answers "how was this table derived" and "what breaks if I change something upstream." Distinct from provenance, which traces a single fact's origin. See [Data lineage & provenance](docs/05-data-platforms/07-data-lineage-provenance.md).

## data provenance
The origin and chain of custody of one specific data value, back to its source. Distinct from lineage, which maps a dataset's transformation graph across systems. See [Data lineage & provenance](docs/05-data-platforms/07-data-lineage-provenance.md).

## OpenLineage
An open standard for emitting lineage events from heterogeneous pipeline tools (Airflow, Spark, dbt, and others) to a common central store, avoiding bespoke pairwise lineage integrations. Ref: [openlineage.io](https://openlineage.io/).

## W3C PROV
A W3C data model for representing provenance — the origin, derivation, and attribution of data — in a tool-agnostic, general form. Ref: [W3C PROV](https://www.w3.org/TR/prov-overview/).

## Change Data Capture
Change Data Capture (often abbreviated CDC) — an integration pattern that tails a source database's transaction log (the Debezium pattern is the common open-source reference) and turns every row change into an event, rather than waiting for the source system to emit one. Captures everything, including what a source's HL7v2/FHIR interface was never configured to message — but exposes the raw internal schema and requires database-level access, so it needs a transformation layer downstream and is a last resort, not a default. See [Event-driven & real-time architecture on modern infra](docs/08-integration/09-event-streaming-modern-infra.md).

## schema registry
A service (Confluent Schema Registry, AWS Glue Schema Registry) that enforces a versioned event-payload contract (Avro/Protobuf/JSON Schema) at write time, rejecting incompatible producer changes before they reach a consumer — the event-stream analogue of a data contract. See [Event-driven & real-time architecture on modern infra](docs/08-integration/09-event-streaming-modern-infra.md).

## SubscriptionTopic
A FHIR R5 resource (usable on R4 and R4B through the [Subscriptions R5 Backport IG](https://build.fhir.org/ig/HL7/fhir-subscription-backport-ig/)) defining a well-known category of change (e.g. "new laboratory Observations"), server-defined and tested, that a client's `Subscription` references instead of inventing its own filter criteria — a more predictable model than R4's original criteria-based subscriptions. See [FHIR version migration](docs/02-interoperability/15-fhir-version-migration.md) and [Event-driven & real-time architecture on modern infra](docs/08-integration/09-event-streaming-modern-infra.md).

## ontology
A formal, machine-interpretable definition of classes and the relations between them, with logic that supports inference (e.g. SNOMED CT, Human Phenotype Ontology, Gene Ontology, DUO) — distinct from a terminology (codes and labels), a knowledge graph (populated instances), and a data model (storage/exchange schema). See [Building knowledge graphs & ontologies](docs/05-data-platforms/09-knowledge-graphs-ontologies.md).

## knowledge graph
A populated graph of entities and relationships organized by an ontology or schema, enabling multi-hop queries, inference, and provenance across heterogeneous sources. The ontology is the meaning; the knowledge graph is the data that uses it. See [Building knowledge graphs & ontologies](docs/05-data-platforms/09-knowledge-graphs-ontologies.md).

## RDF
Resource Description Framework — the W3C data model expressing facts as subject–predicate–object triples identified by IRIs; the basis of OWL ontologies and SPARQL. FHIR defines a Turtle (RDF) serialization. Ref: [W3C RDF](https://www.w3.org/RDF/).

## OWL
Web Ontology Language — the W3C language for authoring ontologies with formal, description-logic-based semantics that support automated reasoning (subsumption, consistency). Ref: [W3C OWL 2](https://www.w3.org/TR/owl2-overview/).

## SPARQL
The W3C query language for RDF graphs. Ref: [SPARQL 1.1](https://www.w3.org/TR/sparql11-overview/).

## SHACL
Shapes Constraint Language — a W3C standard for validating RDF graphs against declared "shapes", the graph equivalent of a data contract. FHIR itself defines its RDF shapes in ShEx instead. Ref: [W3C SHACL](https://www.w3.org/TR/shacl/).

## property graph
A graph model whose nodes and edges carry their own key–value properties, queried with languages such as openCypher, Gremlin, and the ISO standard GQL (ISO/IEC 39075:2024); contrasts with RDF's triple model. See [Building knowledge graphs & ontologies](docs/05-data-platforms/09-knowledge-graphs-ontologies.md).

## OBO Foundry
A community that publishes interoperable biomedical ontologies to shared principles (open licensing, common formats, stable identifiers) — home of ontologies such as Gene Ontology, ChEBI, MONDO, and Uberon. Ref: [OBO Foundry](https://obofoundry.org/).

## UMLS
Unified Medical Language System — the NLM Metathesaurus that maps many biomedical vocabularies onto shared concepts, the practical crosswalk when sources use different code systems. Ref: [UMLS](https://www.nlm.nih.gov/research/umls/index.html).

## GraphRAG
A retrieval-augmented generation pattern that retrieves from a knowledge graph (multi-hop traversal returning structured, attributable facts) instead of, or alongside, text-similarity search. Improves grounding for relationship-heavy questions; does not eliminate confabulation. See [Building knowledge graphs & ontologies](docs/05-data-platforms/09-knowledge-graphs-ontologies.md).

## medallion
The bronze (raw, immutable) → silver (cleaned, conformed) → gold (analytics-ready, e.g. OMOP) layering pattern for refining data in a lakehouse. Ref: [Databricks — medallion](https://www.databricks.com/glossary/medallion-architecture).

## MLLP
Minimal Lower Layer Protocol — the TCP framing that wraps HL7v2 messages between systems; not natively receivable by a plain HTTP endpoint. It provides framing only — no encryption or authentication, so those come from the network layer (VPN or TLS). Ref: [HL7 v2 / MLLP](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185).

## MLOps
The practice of reproducible model training, versioned artifacts, controlled deployment, and continuous monitoring (drift) for production ML; for clinical AI it also carries regulatory traceability. Ref: [Google — MLOps](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning).

## MONAI
Medical Open Network for AI — an open-source PyTorch framework for medical-imaging deep learning (co-developed with NVIDIA); MONAI Deploy packages models for clinical use. Ref: [Project MONAI](https://project-monai.github.io/).

## MRN
Medical Record Number — the unique patient identifier assigned by a healthcare organisation; one of the 18 HIPAA Safe Harbor identifiers.

## NCPDP
National Council for Prescription Drug Programs — the standards body for pharmacy transactions; its Telecommunication (D.0) and Formulary & Benefit standards govern pharmacy claims and PBM messaging. Telecommunication F6 replaces D.0: it may be used from 11 August 2027 and is mandatory from 11 February 2028 ([final rule](https://www.govinfo.gov/content/pkg/FR-2024-12-13/html/2024-29138.htm)). Ref: [ncpdp.org](https://ncpdp.org/).

## NFR
Non-Functional Requirement — a measurable requirement for *how well* a system performs (availability, latency, security, cost, compliance); NFRs drive most architecture. Ref: [arc42 — quality requirements](https://docs.arc42.org/section-10/).

## NIM
NVIDIA Inference Microservices — containerized, optimized model-serving you self-host, so PHI never leaves your boundary to reach a third-party model API. Ref: [NVIDIA NIM](https://www.nvidia.com/en-us/ai/).

## NIST
National Institute of Standards and Technology — US agency publishing cybersecurity frameworks and HIPAA Security Rule implementation guidance (SP 800-66). Ref: [NIST CSF](https://www.nist.gov/cyberframework).

## NVIDIA AI Enterprise
NVIDIA's supported software runtime for deploying its AI/HLS stack consistently across cloud GPUs and on-prem DGX/HGX systems. Ref: [NVIDIA AI Enterprise](https://www.nvidia.com/en-us/data-center/products/ai-enterprise/).

## OMOP CDM
Observational Medical Outcomes Partnership Common Data Model — a standardised schema (current v5.5, released August 2026 and additive over v5.4) for observational health data that enables cross-institution analytics and RWE; maintained by the OHDSI community. Ref: [OMOP CDM](https://ohdsi.github.io/CommonDataModel/).

## ONC
Office of the National Coordinator for Health IT — the US agency regulating certified health IT; § 170.315(g)(10) requires a standardized FHIR API with SMART App Launch. It was styled "ASTP/ONC" from July 2024 until HHS restored the single name ONC on 31 March 2026. Ref: [healthit.gov](https://www.healthit.gov/).

## Parabricks
NVIDIA's GPU-accelerated suite for genomics secondary analysis (GATK, DeepVariant) — a 30x genome in ~10 minutes (up to 107x acceleration with multiple GPUs), free for research via NGC with a licensed NVIDIA AI Enterprise support tier; narrower functionality than DRAGEN but typically cheaper at scale. Ref: [NVIDIA Parabricks](https://www.nvidia.com/en-us/clara/genomics/).

## PBM
Pharmacy Benefit Manager — an organisation that administers prescription-drug benefits for payers: it runs real-time claims adjudication, manages the formulary, negotiates rebates, and processes payments. Ref: [CMS — Part D](https://www.cms.gov/medicare/coverage/prescription-drug-coverage).

## PCCP
Predetermined Change Control Plan — an FDA-reviewed plan (final guidance December 2024, reissued August 2025) that pre-specifies permitted changes to an AI/ML device and how they're validated, so conforming changes ship without a new submission. Ref: [FDA — PCCP](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence).

## PHI
Protected Health Information — individually identifiable health information held by a covered entity or business associate; HIPAA defines 18 identifiers whose presence makes data PHI. Ref: [HHS — PHI / de-identification](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html).

## Alberta Netcare
Alberta's province-wide clinical EHR viewer, one of the longest-running and most comprehensive in Canada — aggregates labs, pharmacy dispenses, imaging reports, and clinical documents province-wide, still substantially on HL7v2/CDA-era feeds. See [Canadian HLS architecture](docs/02-interoperability/17-canadian-hls-architecture.md).

## CA Core+
Canada Health Infoway's ongoing FHIR profile work extending CA Baseline toward broader, deeper coverage — an actively evolving area; confirm current scope directly with Infoway. See [Canadian HLS architecture](docs/02-interoperability/17-canadian-hls-architecture.md).

## PharmaNet
British Columbia's province-wide pharmacy dispense network connecting every dispensing pharmacy in the province. See [Canadian HLS architecture](docs/02-interoperability/17-canadian-hls-architecture.md).

## PHIPA
Personal Health Information Protection Act — Ontario's health-specific privacy law governing custodians of personal health information. Ref: [Ontario IPC — PHIPA](https://www.ipc.on.ca/en/health-individuals/health-privacy-ontario).

## PII
Personally Identifiable Information — information that can identify an individual; PHI is the health-data subset. GDPR and laws like CCPA govern PII broadly.

## PIPEDA
Personal Information Protection and Electronic Documents Act — Canada's federal private-sector privacy law for commercial collection, use, and disclosure of personal information. Ref: [OPC — PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/).

## PMA
Premarket Approval — the FDA's most rigorous pathway, for high-risk (Class III) devices, requiring clinical evidence of safety and effectiveness. Ref: [FDA — PMA](https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-approval-pma).

## Prior Authorization
A payer/PBM requirement that certain drugs or services be approved before they are covered; a major source of administrative burden that FHIR-based APIs (CMS, Da Vinci) aim to streamline. Ref: [CMS — Prior Authorization](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f).

## PS-CA
Pan-Canadian Patient Summary — Canada Health Infoway's FHIR specification (based on the International Patient Summary) for a standardized snapshot of a person's essential health information across care settings. Ref: [Canada Health Infoway](https://www.infoway-inforoute.ca/en/).

## Quebec Law 25
Quebec's modernized private-sector privacy law, introducing GDPR-like obligations (explicit consent, breach reporting, privacy impact assessments). Ref: [CAI Québec](https://www.cai.gouv.qc.ca/).

## RAG
Retrieval-Augmented Generation — grounding an LLM by retrieving relevant passages from a trusted corpus and adding them to the prompt, so answers are sourced and citable; the dominant safe pattern for clinical LLM use. Ref: [SMART Health IT](https://smarthealthit.org/).

## OpenTelemetry
The vendor-neutral instrumentation SDK/API for traces, metrics, and logs — instrument once, export to any observability backend, avoiding re-instrumentation when switching vendors. Ref: [OpenTelemetry](https://opentelemetry.io/). See [Observability for clinical platforms](docs/10-sa-craft/07-observability-for-clinical-platforms.md).

## SLO
Service Level Objective — a target for a service level indicator (e.g. latency, availability), calibrated to how much a given code path matters; paired with an error budget that, once exhausted, pauses feature work for reliability work. See [Observability for clinical platforms](docs/10-sa-craft/07-observability-for-clinical-platforms.md).

## RPO
Recovery Point Objective — the maximum acceptable data loss measured in time; drives backup frequency. Ref: [AWS — RPO/RTO](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html).

## RTO
Recovery Time Objective — the maximum acceptable time to restore a system after a failure. Ref: [AWS — RPO/RTO](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html).

## RWD
Real-World Data — health data collected outside controlled trials (EHRs, claims, pharmacy, labs, registries, wearables). Ref: [FDA — RWE](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence).

## RWE
Real-World Evidence — clinical evidence about a product's use, benefits, or risks derived from analysing RWD; increasingly accepted for regulatory decisions when data and methods are credible. Ref: [FDA — RWE](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence).

## Safe Harbor
A HIPAA de-identification method: remove all 18 specified identifiers (and have no actual knowledge of residual re-identification risk) and the data is no longer PHI. Ref: [HHS — De-identification](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html).

## SaMD
Software as a Medical Device — software intended for a medical purpose without being part of a hardware device; FDA/Health Canada-regulated. Ref: [FDA — SaMD](https://www.fda.gov/medical-devices/digital-health-center-excellence/software-medical-device-samd).

## SMART on FHIR
A standard for launching healthcare apps in an EHR context using OAuth2 authorisation and FHIR data access (current: SMART App Launch v2.2.0, with granular `cruds` scopes). Ref: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/).

## SNOMED CT
Systematized Nomenclature of Medicine — Clinical Terms — a comprehensive clinical terminology for diagnoses, findings, and procedures; the OMOP standard for conditions. Ref: [snomed.org](https://www.snomed.org/).

## SOC 2
System and Organization Controls 2 — an auditing standard for service organisations across security, availability, confidentiality, and privacy; a common baseline trust signal. Ref: [AICPA — SOC 2](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2).

## SQL-on-FHIR
An HL7 specification (SQL on FHIR v2) for defining portable, tabular projections of FHIR data via ViewDefinitions, making FHIR far easier to query with standard analytic/SQL tools. Ref: [SQL on FHIR v2](https://sql-on-fhir.org/ig/).

## TCO
Total Cost of Ownership — the full lifetime cost of a system: build + run + opportunity cost; in HLS, run cost (managed FHIR, genomics, imaging egress) is the common surprise. Ref: [AWS — TCO](https://aws.amazon.com/tco-calculator/).

## QHIN
Qualified Health Information Network — a network designated by TEFCA's Recognized Coordinating Entity to exchange data with other QHINs under the Common Agreement; a health system reaches TEFCA by participating in a QHIN (usually via its HIE or EHR vendor), not by connecting to TEFCA directly. See [USCDI, information blocking & TEFCA: operational labs](docs/02-interoperability/16-uscdi-tefca-labs.md).

## RCE
Recognized Coordinating Entity — the organization (currently The Sequoia Project) that administers TEFCA's Common Agreement and designates QHINs. Ref: [RCE](https://rce.sequoiaproject.org/) · [designated QHINs](https://rce.sequoiaproject.org/designated-qhins/).

## TEFCA
Trusted Exchange Framework and Common Agreement — the US framework (now in production via Qualified Health Information Networks) for nationwide health information exchange, increasingly FHIR-based. Ref: [TEFCA / RCE](https://rce.sequoiaproject.org/).

## TOGAF
The Open Group Architecture Framework — an enterprise-architecture methodology relevant where formal EA governance exists. Ref: [TOGAF](https://www.opengroup.org/togaf).

## Tokenization
Replacing a patient's direct identifiers with an irreversible, consistent token so records about the same person can be linked across organisations without exposing PII — the engine behind RWD/RWE linkage (e.g. Datavant, HealthVerity). Ref: [Datavant — linkage](https://www.datavant.com/).

## Unity Catalog
Databricks' unified governance layer for data and AI assets: column/row-level access control, dynamic masking, lineage, and audit — key for PHI governance. Ref: [Unity Catalog](https://www.databricks.com/product/unity-catalog).

## US Core
The FHIR Implementation Guide defining the minimum data elements and profiles (aligned to USCDI) for US interoperability; required for ONC-certified EHRs. Ref: [US Core IG](https://www.hl7.org/fhir/us/core/).

## USCDI
United States Core Data for Interoperability — the standardized set of health data classes/elements EHRs must support; v3 is the certification baseline since 1 January 2026; newer versions (v6, 2025; v7, July 2026) can be adopted voluntarily through SVAP. US Core implements USCDI in FHIR. Ref: [USCDI](https://www.healthit.gov/isp/united-states-core-data-interoperability-uscdi).

## ViewDefinition
The SQL-on-FHIR artifact that defines a single tabular view over one FHIR resource type using FHIRPath for columns, filters, and unnesting; runnable via `$viewdefinition-run`/`-export` to CSV/NDJSON/Parquet. Ref: [SQL on FHIR — ViewDefinition](https://sql-on-fhir.org/ig/).

## WAF
Well-Architected Framework — cloud-provider frameworks (AWS/GCP/Azure) for reviewing a design across security, reliability, performance, cost, operational excellence, and sustainability pillars. Ref: [AWS WAF](https://aws.amazon.com/architecture/well-architected/).

## WGS
Whole Genome Sequencing — determining the complete DNA sequence of a genome; ~100 GB of raw data per sample at 30× coverage. Ref: [GATK Best Practices](https://gatk.broadinstitute.org/hc/en-us/sections/360007226651-Best-Practices-Workflows).

## 21 CFR Part 11
The FDA regulation governing electronic records and electronic signatures in regulated industries, requiring audit trails, validation, and access controls. Ref: [21 CFR Part 11](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11).

## 42 CFR Part 2
US federal regulation protecting substance-use-disorder treatment records. A 2024 final rule (compliance required February 2026) aligned much of it with HIPAA — a single consent for treatment, payment and operations, and HIPAA breach notification — but Part 2-specific protections remain: a notice must accompany each consented disclosure, records cannot be used in proceedings against the patient, and SUD counseling notes need separate consent. It does not restrict a patient's access to their own record. Ref: [HHS — 42 CFR Part 2 Final Rule](https://www.hhs.gov/hipaa/for-professionals/regulatory-initiatives/fact-sheet-42-cfr-part-2-final-rule/index.html).

## 510(k)
The FDA premarket pathway for a device substantially equivalent to a legally-marketed predicate; the route most AI/ML devices take. Ref: [FDA — 510(k)](https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-notification-510k).

## Apache Iceberg
An open table format that brings ACID transactions, schema/partition evolution, and time travel to data-lake files on object storage — well suited to large, append-heavy datasets like variant stores. Ref: [iceberg.apache.org](https://iceberg.apache.org/).

## C-CDA
Consolidated Clinical Document Architecture — an HL7 standard for structured clinical *documents* in XML (e.g. the Continuity of Care Document); widely used for transitions of care and HIE exchange, alongside FHIR. Ref: [HL7 C-CDA](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=492).

## CMS-0057
The CMS Interoperability and Prior Authorization Final Rule (2024) — requires impacted payers to expand FHIR APIs (Patient/Provider/Payer-to-Payer access) and implement an electronic prior-authorization API, with major requirements phasing in around 2027. Ref: [CMS-0057-F](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f).

## FHIR extension
The standard FHIR mechanism for adding data the base spec doesn't model — an `extension` with a canonical URL defining its meaning and type — so additions stay interoperable rather than proprietary. Ref: [FHIR extensibility](https://hl7.org/fhir/extensibility.html).

## FHIR profile
A `StructureDefinition` that constrains a FHIR resource for a use case (required elements, fixed cardinality, bound value sets, must-support); profiles can only narrow base FHIR, not loosen it. Ref: [FHIR profiling](https://hl7.org/fhir/profiling.html).

## S3 Tables
An AWS service providing fully managed Apache Iceberg tables in Amazon S3, with automatic compaction and table maintenance — Iceberg semantics without the operational overhead. Ref: [Amazon S3 Tables](https://aws.amazon.com/s3/features/tables/).

## TileDB
A storage engine based on sparse/dense multi-dimensional arrays; TileDB-VCF is purpose-built for genomic variant data with efficient cohort queries and incremental ingest. Ref: [TileDB-VCF](https://docs.tiledb.com/main/genomics).

## X12
The ASC X12 EDI standard for US healthcare administrative/financial transactions named by HIPAA — including 837 (claim), 835 (remittance), 270/271 (eligibility), 276/277 (claim status), and 278 (prior authorization). Ref: [x12.org](https://x12.org/).

## mCODE
minimal Common Oncology Data Elements — an HL7 FHIR Implementation Guide (driven by the CodeX accelerator) standardizing core cancer data: primary/secondary cancer conditions, TNM staging, tumor markers, cancer genomics, treatments, and disease status. Ref: [mCODE IG](https://hl7.org/fhir/us/mcode/).

## ICD-O-3
International Classification of Diseases for Oncology, 3rd edition — codes cancer **topography** (site) and **morphology** (histology/behavior); used by pathology and cancer registries, distinct from ICD-10. Ref: [WHO ICD-O](https://www.who.int/standards/classifications/other-classifications/international-classification-of-diseases-for-oncology).

## TNM staging
The AJCC/UICC cancer staging system — Tumor (T), Nodes (N), Metastasis (M) combined into a stage group; has clinical and pathologic variants; staging elements sit in [USCDI+ Cancer](https://isp.healthit.gov/uscdi-data-class/cancer-care), not in core USCDI. Ref: [AJCC](https://www.facs.org/quality-programs/cancer-programs/american-joint-committee-on-cancer/).

## NAACCR
North American Association of Central Cancer Registries — maintains the data dictionary and transmission standard for mandated reporting to central cancer registries (annual versions). Ref: [naaccr.org](https://www.naaccr.org/).

## GA4GH
Global Alliance for Genomics and Health — the body that publishes interoperable standards for sharing genomic data (VRS, Phenopackets, htsget, Beacon, DUO, Passports). Ref: [ga4gh.org](https://www.ga4gh.org/).

## VRS
GA4GH Variation Representation Specification — a computable, normalized way to represent and identify genetic variants so the same variant gets the same identifier across systems (federated matching). Ref: [vrs.ga4gh.org](https://vrs.ga4gh.org/).

## Phenopackets
A GA4GH standard packaging an individual's phenotype, disease, and genotype in a computable form; interoperates with FHIR for precision-medicine exchange. Ref: [Phenopackets](https://www.ga4gh.org/product/phenopackets/).

## Beacon
A GA4GH discovery API (v2) that answers whether a dataset contains a given variant or query without exposing record-level data — enabling federated discovery across genomic cohorts. Ref: [Beacon v2](https://docs.genomebeacons.org/).

## htsget
A GA4GH protocol for secure HTTP streaming of sequencing reads/variants (BAM/CRAM/VCF) by genomic region, so clients fetch only the data they need. Ref: [htsget](https://samtools.github.io/hts-specs/htsget.html).

## DUO
Data Use Ontology — a GA4GH standard for machine-readable encoding of a dataset's permitted uses/consent (e.g. disease-specific research only), enabling consent-aware data access. Ref: [DUO](https://www.ga4gh.org/product/data-use-ontology-duo/).

## GA4GH Driver Project
A large genomics initiative (e.g. 1000 Genomes, Genomics England 100,000 Genomes Project, All of Us, Matchmaker Exchange) that supplies real requirements and pilots a GA4GH standard before broad adoption — the discipline that keeps GA4GH standards grounded in actual deployments. Ref: [GA4GH Driver Projects](https://www.ga4gh.org/how-we-work/driver-projects/).

## RefGet
A GA4GH standard for retrieving a reference sequence by a checksum-based identifier instead of a filename or loosely-versioned label, removing ambiguity about which exact reference build a coordinate is relative to. Ref: [RefGet](https://www.ga4gh.org/product/refget-sequences/). See [Genomics data standards & GA4GH](docs/07-genomics/04-genomics-data-standards.md).

## Crypt4GH
A GA4GH file-encryption standard for genomic files at rest and in transit, used by archives like the European Genome-phenome Archive (EGA) so an archive operator doesn't need plaintext access to be a trusted party. Ref: [Crypt4GH](https://samtools.github.io/hts-specs/crypt4gh.pdf).

## Workflow Execution Service
Workflow Execution Service (WES; not to be confused with whole-exome sequencing) — a GA4GH common REST API for submitting and monitoring a workflow run regardless of the underlying engine (Cromwell, Toil, Arvados), sitting above CWL/WDL/Nextflow. Ref: [GA4GH WES](https://www.ga4gh.org/product/workflow-execution-service-wes/). See [Genomics data standards & GA4GH](docs/07-genomics/04-genomics-data-standards.md).

## TES
Task Execution Service — a GA4GH common API for executing one containerized task on diverse compute backends, the portable layer underneath a workflow engine. Ref: [GA4GH TES](https://www.ga4gh.org/product/task-execution-service-tes/).

## TRS
Tool Registry Service — a GA4GH common API for describing and discovering versioned bioinformatics tools and workflows; Dockstore is the best-known TRS-compliant registry. Ref: [GA4GH TRS](https://www.ga4gh.org/product/tool-registry-service-trs/) · [Dockstore](https://dockstore.org/).

## Matchmaker Exchange
A real, running federated network for rare-disease diagnosis that fans a genotype/phenotype query across independently-operated nodes (PhenomeCentral, GeneMatcher, DECIPHER, and others) to find similar profiles elsewhere, without exposing each node's full patient dataset. Ref: [Matchmaker Exchange](https://www.matchmakerexchange.org/). See [Genomics data standards & GA4GH](docs/07-genomics/04-genomics-data-standards.md).

## Synthea
An open-source (MITRE, Apache-2.0) synthetic patient population simulator that generates realistic but entirely fictional lifelong health records, exported as FHIR/US Core, Bulk FHIR, C-CDA, and CSV — the standard PHI-free data source for labs and demos. Ref: [Synthea](https://synthetichealth.github.io/synthea/).

## FAIR
A set of data-stewardship principles — Findable, Accessible, Interoperable, Reusable — that is the north star for life-science data strategy and the prerequisite for AI-ready data. Ref: [GO FAIR](https://www.go-fair.org/fair-principles/).

## data mesh
A decentralized data-architecture approach where domain teams own their data as products on a shared self-serve platform, under federated governance — suited to large orgs with mature domains. Ref: [Data mesh principles](https://martinfowler.com/articles/data-mesh-principles.html).

## data fabric
An architecture that uses a metadata/virtualization layer to connect and access data across many disparate sources without first consolidating them — useful over hard-to-replace legacy systems.

## data product
A dataset treated as a product: with a clear owner, documented interface/contract, quality SLA, and consumers — the unit of a data mesh and a discipline usable in any architecture.

## CDO
Chief Data Officer — the executive who owns the organization's data vision, governance, and value strategy; the typical sponsor of an HLS/biotech data strategy.

## CRO
Contract Research Organization — a company (e.g. IQVIA, ICON, Parexel) that pharma/biotech sponsors outsource clinical-trial execution to: patient recruitment, site monitoring, data management, regulatory submissions. Over half of industry-sponsored trials now run through a CRO. Ref: [CRO overview](https://en.wikipedia.org/wiki/Contract_research_organization).

## AMC
Academic Medical Center — a hybrid provider-and-research institution (a teaching hospital tied to a university) where both HIPAA (care) and GxP/IRB (research) regulatory regimes apply within the same organization.

## CPHIMS
Certified Professional in Healthcare Information and Management Systems — a HIMSS credential validating broad healthcare-IT management knowledge. Ref: [HIMSS CPHIMS](https://www.himss.org/certification/cphims).

## ASTP/ONC
The name ONC carried from a July 2024 HHS reorganization (Assistant Secretary for Technology Policy/Office of the National Coordinator for Health IT) until 31 March 2026, when HHS restored the single name ONC. Documents from that period use "ASTP/ONC"; this book uses "ONC". Ref: [healthit.gov](https://www.healthit.gov/).

## EU AI Act
The EU's cross-sector AI law. AI that is, or is a safety component of, an MDR/IVDR device requiring third-party conformity assessment is high-risk. After Regulation (EU) 2026/1744 (in force 27 July 2026), high-risk obligations apply from 2 December 2027 for Annex III use cases and from 2 August 2028 for Annex I products such as medical devices. Ref: [EU AI Act](https://artificialintelligenceact.eu/). See [EU AI Act & global AI regulation](docs/06-ai-ml/06-eu-ai-act.md).

## Digital Omnibus on AI
Regulation (EU) 2026/1744, in force 27 July 2026, which amended the EU AI Act's timetable: high-risk obligations now apply from 2 December 2027 (Annex III use cases) and 2 August 2028 (Annex I products such as medical devices). Ref: [AI Act Article 113](https://artificialintelligenceact.eu/article/113/). See [EU AI Act & global AI regulation](docs/06-ai-ml/06-eu-ai-act.md).

## Gravity Project
The HL7 FHIR accelerator that standardized Social Determinants of Health (SDOH) data — profiles on Condition/Observation/Goal/ServiceRequest, and the source of the SDOH data elements added in USCDI v2 (2021). Ref: [Gravity Project](https://thegravityproject.net/). See [SDOH & health equity data](docs/02-interoperability/18-sdoh-health-equity.md).

## PRAPARE
Protocol for Responding to and Assessing Patients' Assets, Risks, and Experiences — a widely used, standardized SDOH screening instrument for primary care and community health center settings. Ref: [PRAPARE](https://prapare.org/). See [SDOH & health equity data](docs/02-interoperability/18-sdoh-health-equity.md).

## AHC-HRSN
Accountable Health Communities Health-Related Social Needs screening tool — a CMS-developed standardized SDOH screening instrument, originally built for the Accountable Health Communities model. Ref: [CMS — AHC Model](https://innovation.cms.gov/innovation-models/ahcm).

## Z-codes
The ICD-10-CM Z55–Z65 range ("persons with potential health hazards related to socioeconomic and psychosocial circumstances") — the standard diagnosis-adjacent coding for SDOH problems, historically under-coded because it hasn't directly driven reimbursement. See [SDOH & health equity data](docs/02-interoperability/18-sdoh-health-equity.md).

## closed-loop referral
A referral architecture pattern where a clinical system's identified need (e.g. via SDOH screening) is sent to a service provider and an outcome/status update flows back, closing the loop — as opposed to a one-way referral with no return data. Commercial platforms in this category include Unite Us and findhelp.

## HEDIS
Healthcare Effectiveness Data and Information Set — NCQA's dominant payer quality-measurement standard, spanning effectiveness of care, access, member experience, and utilization; moving from claims+chart-abstraction "hybrid" measures toward ECDS/FHIR-based reporting. Ref: [NCQA HEDIS](https://www.ncqa.org/hedis/).

## HCC
Hierarchical Condition Category — the diagnosis-code-derived category system used to risk-adjust health-plan payment to a population's actual health risk; under-documented conditions understate HCC risk scores and payment.

## DRG
Diagnosis-Related Group — the unit of Medicare's inpatient prospective payment system: a hospital is paid a fixed amount per admission based on the assigned DRG (diagnoses, procedures, complications/comorbidities), regardless of the actual cost of the stay — making documentation completeness a direct revenue lever. Ref: [CMS — IPPS](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps). See [Health system operations](docs/00-orientation/04-health-system-operations.md).

## RVU
Relative Value Unit — the unit behind Medicare's RBRVS used to pay physicians for outpatient/professional-fee work; many health systems still tie physician compensation directly to RVUs produced. Ref: [CMS — RBRVS](https://www.cms.gov/medicare/payment/fee-schedules/physician). See [Health system operations](docs/00-orientation/04-health-system-operations.md).

## capitation
A payment model where a provider receives a fixed amount per member per month regardless of utilization, flipping the financial incentive from fee-for-service: fewer, better-coordinated encounters increase margin instead of more encounters increasing revenue. See [Health system operations](docs/00-orientation/04-health-system-operations.md).

## SBAR
Situation, Background, Assessment, Recommendation — the dominant structured clinical-handoff format (e.g. nursing shift change), designed to transfer clinical judgment between people, not just data between systems.

## risk adjustment
The practice of pricing health-plan payment to enrollee health risk (via HCC coding), run prospectively (prior-year data), concurrently (real-time, during the encounter), or retrospectively (post-claims chart review) to correct under-coding.

## cohort diagnostics
An OHDSI HADES R package that validates a cohort definition before it is trusted in a study — checking incidence rate over time/across databases, index-event breakdown, and orphan concepts; run per site since the same definition can behave sanely at one site and not another. Ref: [Book of OHDSI](https://ohdsi.github.io/TheBookOfOhdsi/). See [OHDSI end-to-end](docs/05-data-platforms/06-ohdsi-study-package.md).

## HADES
Health Analytics Data-to-Evidence Suite — the family of OHDSI R packages (CohortMethod, SelfControlledCaseSeries, PatientLevelPrediction, EvidenceSynthesis) that perform observational analysis on OMOP CDM data, sharing a common target/comparator/outcome cohort framework. Ref: [OHDSI HADES packages](https://ohdsi.github.io/Hades/packages.html).

## empirical calibration
The OHDSI technique of running an analysis pipeline against negative control outcomes (with no plausible causal link to the exposure) to measure a method's real systematic error on a given database, then using that distribution to recalibrate the real result's p-value and confidence interval. Ref: [EmpiricalCalibration](https://ohdsi.github.io/EmpiricalCalibration/). See [OHDSI end-to-end](docs/05-data-platforms/06-ohdsi-study-package.md).

## negative control
An outcome (or exposure) with no plausible causal relationship to what's being studied, used to detect and calibrate for residual bias in an observational analysis — its estimated effect should center on the null if the method is unbiased.

## Strategus
An OHDSI R package that executes a study defined as a JSON analysis specification — cohort definitions, analysis modules, negative controls and execution settings — so the same specification runs unchanged at any network site against its own OMOP CDM, returning only aggregate results. Ref: [OHDSI Strategus](https://ohdsi.github.io/Strategus/).

## Da Vinci Project
The HL7 FHIR accelerator producing implementation guides for payer-provider data exchange and value-based care — including HRex, CRD, DTR, PAS, CDex, DEQM (Gaps in Care), Risk Adjustment, and PDex. Ref: [HL7 Da Vinci](https://www.hl7.org/about/davinci/).

## CDISC
Clinical Data Interchange Standards Consortium — maintains the standards (CDASH, SDTM, ADaM, ODM) that make clinical-trial data consistent, submittable, and analyzable across the industry. Ref: [cdisc.org](https://www.cdisc.org/standards).

## CDASH
Clinical Data Acquisition Standards Harmonization — the CDISC standard for structuring case report form (CRF) fields at data collection time, in the EDC system.

## SDTM
Study Data Tabulation Model — the CDISC standard for organizing collected trial data into standardized domains/tables for regulatory submission and review.

## ADaM
Analysis Data Model — the CDISC standard for deriving analysis-ready datasets from SDTM, used for statistical analysis and submission.

## EDC
Electronic Data Capture — the system of record where site staff enter patient data during a clinical trial (e.g. Medidata Rave, Oracle InForm, Veeva Vault EDC); distinct from a CTMS, which manages trial operations rather than data.

## CTMS
Clinical Trial Management System — manages trial operations (site selection, enrollment tracking, monitoring visits, budgets), as distinct from the EDC system that holds the trial data itself.

## NHS DSPT
The NHS Data Security and Protection Toolkit — the UK's mandatory annual self-assessment for organisations with access to NHS patient data; higher-tier organisations assess against the Cyber Assessment Framework (CAF) with mandatory independent audit. Ref: [DSPT](https://www.dsptoolkit.nhs.uk/).

## PMDA
Pharmaceuticals and Medical Devices Agency — Japan's regulator for drugs and medical devices (under MHLW), the FDA/EMA counterpart for the Japanese market. Ref: [PMDA](https://www.pmda.go.jp/english/).

## TGA
Therapeutic Goods Administration — Australia's medical device and therapeutic goods regulator, covering software/AI-based medical devices via the ARTG register.

## MPI
Master Patient Index (or EMPI — Enterprise MPI) — the system that reconciles patient identity across every source feeding a platform, using deterministic, probabilistic, or hybrid/AI-assisted matching to produce one golden record per patient. Ref: [ONC — patient identity and record matching](https://www.healthit.gov/topic/patient-identity-and-patient-record-matching).

## NPI
National Provider Identifier — the unique identifier assigned to every US healthcare provider (individual or organization), the canonical provider identifier to use in a data model instead of local system IDs or names.

## NPPES
National Plan and Provider Enumeration System — the CMS system that assigns and publicly registers NPIs. Ref: [NPPES](https://nppes.cms.hhs.gov/).

## cloud repatriation
Moving workloads from public cloud back to private cloud or on-premises infrastructure — often motivated by cost at scale or vendor lock-in concerns; a live 2025-26 industry trend, not a niche pattern. See [On-premises & hybrid](docs/04-cloud-platforms/06-on-prem-hybrid.md) and [Cloud portability & avoiding lock-in](docs/04-cloud-platforms/08-portability-lock-in.md).

## CWL
Common Workflow Language — a vendor-neutral workflow standard with many independent implementations (Toil, Arvados, cwltool, and commercial platforms), favored where a pipeline must run unmodified across multiple institutions' infrastructure. Ref: [commonwl.org](https://www.commonwl.org/).

## WDL
Workflow Description Language — a workflow specification (not a combined engine) requiring a separate execution engine (Cromwell, miniwdl, or a vendor's interpreter); strong in the Broad Institute/Terra/GATK ecosystem. Ref: [Cromwell](https://cromwell.readthedocs.io/).

## DRAGEN
Illumina's FPGA-accelerated secondary-analysis platform — processes a 30x genome in ~25 minutes versus 15+ hours CPU-only; broader clinical functionality (single-cell, pharmacogenomic star-allele calling) than GPU alternatives, but the license typically dominates cloud run cost. Ref: [Illumina DRAGEN](https://www.illumina.com/products/by-type/informatics-products/dragen-secondary-analysis.html).

## DNAnexus
A managed genomics platform available on AWS, Azure and Oracle Cloud regions supporting WDL/CWL/Nextflow execution with its own workflow interpreter; HIPAA/GDPR/ISO 27001/SOC 2 certified and powers the UK Biobank Research Analysis Platform. Ref: [dnanexus.com](https://www.dnanexus.com/) · [regions](https://documentation.dnanexus.com/developer/api/regions).

## CRAM
A reference-based, compressed alternative to BAM for aligned sequencing reads — typically 30-60% smaller than the equivalent BAM by storing differences from a reference genome rather than full sequences; requires the exact reference used for compression to be retained for decompression.

## pajama time
Clinician EHR/documentation work completed outside scheduled clinical hours — a widely tracked burnout proxy metric, often surfaced natively by EHR vendor analytics (e.g. Epic Signal). See [EHR usability & clinical documentation burden](docs/08-integration/07-ehr-usability-documentation-burden.md).

## ambient clinical documentation
A category of AI tooling that captures the audio of a patient encounter and drafts a clinical note via transcription + LLM summarization, with mandatory clinician review before the note enters the legal record — an "AI scribe." See [EHR usability & clinical documentation burden](docs/08-integration/07-ehr-usability-documentation-burden.md).

## alert fatigue
The clinical-safety failure mode where high false-alarm rates from monitoring/CDS systems train clinicians to routinely override or ignore alerts, reducing responsiveness to genuine deterioration; the central design constraint for real-time streaming clinical analytics. See [Real-time streaming clinical analytics](docs/08-integration/04-realtime-streaming-analytics.md).

## MCP
Model Context Protocol — an open protocol (Anthropic, Nov 2024; donated to the Linux Foundation's Agentic AI Foundation, Dec 2025) standardizing how AI agents discover and call external tools and data sources (the specification is versioned by date; 2026-07-28 is the revision this book cites); the "agent-facing contract" that sits above FHIR's "system-facing contract" in an AI-agent-over-FHIR architecture. Ref: [modelcontextprotocol.io](https://modelcontextprotocol.io/). See [AI agents on FHIR](docs/02-interoperability/14-ai-agents-on-fhir.md).

## R4B
An interim FHIR release (4.3.0, 2022) between R4 and R5. It is compatible with R4 for most resources but not strictly additive: it replaced the medication-definition and evidence resources and added types such as CodeableReference. Ref: [HL7 — R4B explained](https://hl7.org/fhir/R4B/r4b-explanation.html). See [FHIR version migration & compatibility](docs/02-interoperability/15-fhir-version-migration.md).

## CodeableReference
A FHIR data type (introduced in R4B, used widely in R5) that merges what R4 modeled as two separate elements (a `CodeableConcept` and a `Reference`, e.g. `MedicationRequest.reasonCode`/`reasonReference`) into one field that can hold either — a common source of silent breakage when migrating R4 code to R5. See [FHIR version migration & compatibility](docs/02-interoperability/15-fhir-version-migration.md).

## PKCE
Proof Key for Code Exchange — the OAuth extension (baked into OAuth 2.1, and required for every app by SMART App Launch v2) that lets a browser/mobile app complete the authorization-code flow without a client secret it cannot safely hold: it sends a hashed `code_challenge` and proves possession of the `code_verifier` at token exchange. See [Building a SMART on FHIR app](docs/08-integration/08-building-smart-app.md).

## public client
An OAuth/SMART client that cannot keep a secret (a browser SPA or mobile app, where an embedded secret is extractable from shipped code) and therefore relies on PKCE alone — as opposed to a confidential client, which uses PKCE plus a server-side secret or key. See [Building a SMART on FHIR app](docs/08-integration/08-building-smart-app.md).

## LLM gateway
A single mediation point every model call routes through, applying API-gateway concerns (routing, fallback, caching, rate/cost limits, central audit) to LLM traffic — and, in HLS, the enforcement point for the PHI-safe inference boundary. See [Building a production GenAI application for HLS](docs/06-ai-ml/10-genai-app-stack.md).

## eval harness
A curated test set a GenAI application is scored against on every prompt/model/config change, run as a regression gate in CI — the GenAI analogue of the validation-plan discipline, and much of the validation evidence for a regulated GenAI system. See [Building a production GenAI application for HLS](docs/06-ai-ml/10-genai-app-stack.md).

## guardrails
Boundary checks on a GenAI application's input (PHI detection, prompt-injection defense, policy) and output (grounding/faithfulness, PHI filtering, safety) — two distinct jobs, both required for clinical use. See [Building a production GenAI application for HLS](docs/06-ai-ml/10-genai-app-stack.md).

## OAuth 2.1
The consolidated OAuth authorization framework (folding in security best practices like mandatory PKCE) that both SMART on FHIR and the MCP Authorization specification build on — the client/authorization-server split an SA should recognize as the same pattern in both contexts.

## Cortex Guard
A Snowflake Cortex option that filters harmful or unsafe content from LLM responses. It is a content-safety filter, not a PHI/PII control — it does not detect or redact identifiers, which needs separate redaction and access controls. Ref: [Snowflake — AI_COMPLETE](https://docs.snowflake.com/en/sql-reference/functions/ai_complete-single-string). See [Snowflake for HLS](docs/04-cloud-platforms/05-snowflake.md).

## Gemini platform
Google Cloud's machine-learning and generative-AI platform — the product long known as Vertex AI, renamed Gemini Enterprise Agent Platform in April 2026 and shown in Google's documentation as "Gemini platform" as of December 2026. Ref: [Google Cloud docs](https://docs.cloud.google.com/gemini/platform/machine-learning). See [GCP for HLS](docs/04-cloud-platforms/02-gcp.md).

## Open Integration Engine
The open-source (MPL-2.0) community fork of Mirth Connect, created after NextGen moved Mirth Connect to a commercial-only licence from version 4.6. Ref: [Open Integration Engine](https://github.com/OpenIntegrationEngine/engine).

## limited data set
PHI with 16 categories of direct identifiers removed (dates and some geography may remain) that a covered entity may disclose for research, public health or health care operations under a data use agreement — a middle path between identifiable PHI and de-identified data. Ref: [45 CFR 164.514(e)](https://www.ecfr.gov/current/title-45/section-164.514). See [De-identification & consent](docs/03-compliance/04-deidentification-consent.md).

## FTC Health Breach Notification Rule
The US rule (16 CFR Part 318) that imposes breach-notification duties on vendors of personal health records and health apps that are not covered by HIPAA. Ref: [16 CFR Part 318](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-318). See [Which compliance regime applies?](docs/03-compliance/06-compliance-decision-guide.md).

## APPI
Japan's Act on the Protection of Personal Information — the country's general privacy law, enforced by the Personal Information Protection Commission; health data is "special care-required" personal information. Ref: [PPC — laws](https://www.ppc.go.jp/en/legal/). See [Regional compliance](docs/03-compliance/05-regional-compliance.md).

## predicate rule
The underlying FDA regulation (for example GLP, GCP or GMP rules) that requires a record to be kept or signed; 21 CFR Part 11 then sets the conditions for keeping that record or signature electronically. See [GxP & 21 CFR Part 11](docs/03-compliance/02-gxp-part11.md).

## MyCSF
HITRUST's assessment platform, where an organization scopes an assessment, scores requirement statements, attaches evidence and requests inheritance of controls from a certified provider under the Shared Responsibility Matrix. Ref: [HITRUST — shared responsibility and inheritance](https://hitrustalliance.net/shared-responsibility-and-inheritance-program). See [HITRUST evidence pack lab](docs/03-compliance/08-hitrust-evidence-lab.md).

## SVAP
Standards Version Advancement Process — ONC's route for health IT developers to certify voluntarily to newer approved versions of standards (for example a later USCDI or US Core release) ahead of any regulatory mandate. Ref: [ONC — SVAP](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/). See [USCDI, information blocking & TEFCA: operational labs](docs/02-interoperability/16-uscdi-tefca-labs.md).

## CACDI
Canadian Core Data for Interoperability — CIHI's national core data set, the Canadian analogue of USCDI, which the CA Core+ FHIR profiles are aligned to. Ref: [CIHI — connected care](https://www.cihi.ca/en/connected-care). See [Canadian HLS architecture](docs/02-interoperability/17-canadian-hls-architecture.md).

## Dataset-JSON
A CDISC exchange standard for clinical-trial datasets, proposed as a modern alternative to SAS XPT. FDA has requested comments on it but, as of December 2026, still requires XPT for submissions. Ref: [CDISC — Dataset-JSON](https://www.cdisc.org/standards/data-exchange/dataset-json). See [Clinical trial technology](docs/02-interoperability/12-clinical-trial-tech.md).

## RADV
Risk Adjustment Data Validation — CMS's audit programme that checks the diagnoses Medicare Advantage plans submit for risk adjustment against the medical record, and recovers overpayments. Ref: [CMS — RADV](https://www.cms.gov/data-research/monitoring-programs/medicare-risk-adjustment-data-validation-program). See [Payer data & value-based care](docs/02-interoperability/11-payer-value-based-care.md).

## QMSR
Quality Management System Regulation — FDA's device quality-system rule (21 CFR Part 820 as revised, effective 2 February 2026), which incorporates ISO 13485:2016 by reference and replaced the former Quality System Regulation. Ref: [FDA — QMSR FAQ](https://www.fda.gov/medical-devices/quality-management-system-regulation-qmsr/quality-management-system-regulation-frequently-asked-questions). See [FDA SaMD & GMLP](docs/06-ai-ml/05-fda-samd.md).


## joint genotyping
Calling genotypes across a whole cohort from per-sample gVCFs, so every sample has a call at every variant site. Adding a sample means re-genotyping the cohort — a different problem from appending that sample's rows to a variant store. See [Variant stores & scale](docs/07-genomics/02-variant-stores.md).

## UCUM
Unified Code for Units of Measure — the code system for units in lab results and FHIR `Quantity` values. LOINC identifies the test; UCUM identifies the unit. Ref: [ucum.org](https://ucum.org/). See [LIS architecture](docs/08-integration/05-lis-architecture.md).

## XCPD and XCA
IHE Cross-Community Patient Discovery and Cross-Community Access — the profiles for finding a patient in another community and then querying and retrieving their documents; the basis of document exchange between HIE networks and of QHIN query. Ref: [IHE ITI Technical Framework](https://profiles.ihe.net/ITI/TF/Volume1/ch-27.html). See [HIE architecture](docs/08-integration/06-hie-architecture.md).

## Open Data Contract Standard
Open, YAML-based standard for data contracts (schema, quality, ownership and service levels), maintained by the Bitol project under LF AI & Data; it succeeds the deprecated Data Contract Specification. Ref: [ODCS](https://bitol-io.github.io/open-data-contract-standard/latest/). See [Governance & data contracts](docs/05-data-platforms/03-governance-contracts.md).

## target-trial emulation
Designing an observational study by first writing down the protocol of the randomized trial it stands in for, then emulating each element (eligibility, treatment assignment, start of follow-up, outcome) in real-world data. Ref: [Hernán & Robins 2016](https://doi.org/10.1093/aje/kwv254). See [Real-world data & evidence](docs/05-data-platforms/02-rwd-rwe.md).

## DARWIN EU
The European Medicines Agency's federated network for generating real-world evidence from data partners across the EU, using the OMOP common data model. Ref: [EMA — DARWIN EU](https://www.ema.europa.eu/en/about-us/how-we-work/data-regulation-big-data-other-sources/real-world-evidence/data-analysis-real-world-interrogation-network-darwin-eu). See [Real-world data & evidence](docs/05-data-platforms/02-rwd-rwe.md).

## Biolink Model
Open data model defining the types of entities and associations in biological knowledge graphs, used to make graphs from different sources interoperable. Ref: [Biolink Model](https://biolink.github.io/biolink-model/). See [Knowledge graphs & ontologies](docs/05-data-platforms/09-knowledge-graphs-ontologies.md).

## AIAST
The HL7 security label for "Artificial Intelligence asserted" content, placed in a FHIR resource's `meta.security` to mark data that an AI system produced. Ref: [HL7 AI Transparency on FHIR](https://hl7.org/fhir/uv/aitransparency/). See [AI with FHIR](docs/02-interoperability/08-ai-with-fhir.md).

## CARIN Blue Button
The FHIR implementation guide for sharing payer claims data with members, represented as `ExplanationOfBenefit` resources. CMS recommends it for the Patient Access API but does not require it. Ref: [CARIN Blue Button IG](https://hl7.org/fhir/us/carin-bb/). See [FHIR R4](docs/02-interoperability/01-fhir.md).


## break-glass
Emergency override of normal access restrictions so a clinician can reach a record when care requires it, with the reason captured and the access logged and reviewed afterwards. Ref: [HL7 purpose-of-use codes](https://terminology.hl7.org/CodeSystem-v3-ActReason.html). See [Security review](docs/10-sa-craft/02-security-review.md).

## ATNA
IHE Audit Trail and Node Authentication — the profile that specifies authenticated connections between systems and a common audit-record format sent to an audit repository. Ref: [IHE ITI Technical Framework](https://profiles.ihe.net/ITI/TF/Volume1/ch-9.html). See [Security review](docs/10-sa-craft/02-security-review.md).

## TEAM
Transforming Episode Accountability Model — CMS's mandatory episode-based payment model for selected inpatient hospitals, running from 1 January 2026 to 31 December 2030. Ref: [CMS — TEAM](https://www.cms.gov/priorities/innovation/innovation-models/team-model). See [Health system operations](docs/00-orientation/04-health-system-operations.md).

## BALP
IHE Basic Audit Log Patterns — an implementation guide that profiles FHIR `AuditEvent` for common operations, so different systems record access the same way. Ref: [IHE BALP](https://profiles.ihe.net/ITI/BALP/index.html). See [Well-Architected frameworks](docs/01-foundations/01-well-architected.md).

## NIS2
Directive (EU) 2022/2555 on cybersecurity, which covers health among its sectors and requires in-scope entities to give an early warning of a significant incident within 24 hours. It applies through each member state's transposing law. Ref: [Directive (EU) 2022/2555](https://eur-lex.europa.eu/eli/dir/2022/2555/oj). See [Regional compliance](docs/03-compliance/05-regional-compliance.md).
