# Maintenance & freshness

> _Last reviewed: 2026-12-27._

Health and life science architecture rests on facts that expire: rules phase in or are withdrawn, standards publish new versions, cloud services are renamed or retired. This page is the bootcamp's **freshness policy**. It says what the date under each chapter title means, how often the material is re-checked, and which facts you should confirm yourself before a design depends on them.

## What "Last reviewed" means

- Every chapter carries a `Last reviewed: <date>` line under its title. It is the date on which the chapter's facts were **last re-checked against their sources**. It is not the date of the last typo fix.
- The date on the chapter is the only authority. If a chapter shows an older date than its neighbours, it has not been re-checked since that date, whatever this page says.
- The whole book was re-verified in **December 2026** after an independent chapter-by-chapter assessment (November 2026) found stale and wrong statements, including on an earlier version of this page.
- Reviews are due **quarterly**, and sooner when one of the watchlist items below changes.
- Regulatory dates, product status and prices are written as "as of" statements on purpose. Confirm them at the linked source before you commit a design, a contract or a compliance position to them.
- The [CHANGELOG](../../CHANGELOG.md) records what changed in each revision.

## How a review is done

A review of one chapter is a fixed routine, and you can run the same routine on your own design documents:

1. List every statement that has a date, a version number, a product name, a price or a legal citation.
2. Open the primary source for each one: the Federal Register or eCFR for US rules, EUR-Lex or the Commission for EU law, the standards body for a specification, the vendor's documentation and lifecycle page for a service. A news article or a vendor blog is a lead, not a source.
3. Correct the text, or remove the specific if it cannot be confirmed. A link to the page that holds the current list is better than a confident number that may be wrong.
4. Check that every link still resolves and still says what the chapter says it does.
5. Update the `Last reviewed` date only after steps 1 to 4 are complete for the whole chapter.

## Time-sensitive watchlist

State as of **December 2026**. Each row names the page to re-check and the chapters that depend on it.

### United States: rules and programmes

| Topic | State as of December 2026 | Re-check at | Chapters affected |
| --- | --- | --- | --- |
| **ONC certification rules** (HTI-1, HTI-2, HTI-5) | HTI-1's decision support intervention (DSI) criterion has applied since 1 Jan 2025. The remaining HTI-2 proposals were withdrawn on 29 Dec 2025. The **HTI-5 final rule** (91 FR 67916, published 28 Oct 2026) takes effect on 28 Dec 2026, with a few provisions on 1 Jan 2027. It removes 14 certification criteria and revises 7, and it removes the DSI source-attribute ("model card") and intervention risk-management requirements. | [Federal Register, HTI-5 final rule](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity) · [HTI-2 withdrawal](https://www.federalregister.gov/documents/2025/12/29/2025-23890/health-data-technology-and-interoperability-patient-engagement-information-sharing-and-public-health) | [MLOps governance](../06-ai-ml/04-mlops-governance.md) · [USCDI and TEFCA labs](../02-interoperability/16-uscdi-tefca-labs.md) · [Capstone exemplar](../10-sa-craft/04-capstone-exemplar.md) |
| **USCDI and US Core** | Three versions matter at once. Required for certification: USCDI v3. Optional through the Standards Version Advancement Process: USCDI v6 and US Core 9.0.0, usable from 29 Aug 2026. Latest published: USCDI v7, released 23 Jul 2026. ONC is targeting a draft v8 for January 2027. | [ONC SVAP page](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/) · [ONC Standards Bulletin 2026-2](https://healthit.gov/standards-and-technology/onc-standards-bulletin/onc-standards-bulletin-2026-2/) | [FHIR profiles](../02-interoperability/06-fhir-profiles-us-ca.md) · [USCDI and TEFCA labs](../02-interoperability/16-uscdi-tefca-labs.md) |
| **CMS interoperability rules** | **CMS-0057-F**: some provisions applied from 1 Jan 2026; the API requirements apply primarily from 1 Jan 2027. **CMS-0062-P** (interoperability standards and prior authorization for drugs) was proposed on 14 Apr 2026 and is not final; most of its proposed dates are 1 Oct 2027. | [CMS-0057-F page](https://www.cms.gov/priorities/burden-reduction/overview/interoperability/policies-regulations/cms-interoperability-prior-authorization-final-rule-cms-0057-f) · [CMS-0062-P fact sheet](https://www.cms.gov/newsroom/fact-sheets/2026-cms-interoperability-standards-prior-authorization-drugs-proposed-rule) | [Payer and value-based care](../02-interoperability/11-payer-value-based-care.md) · [FHIR profiles](../02-interoperability/06-fhir-profiles-us-ca.md) |
| **TEFCA** | In production through designated QHINs. The list of QHINs, the supported exchange purposes and the FHIR roadmap all change. | [RCE list of designated QHINs](https://rce.sequoiaproject.org/designated-qhins/) · [ONC TEFCA page](https://healthit.gov/policy/tefca/) | [USCDI and TEFCA labs](../02-interoperability/16-uscdi-tefca-labs.md) · [HIE architecture](../08-integration/06-hie-architecture.md) |
| **HIPAA rulemaking** | A **Privacy Rule final rule** was published on 19 Nov 2026 (91 FR 74848): effective 19 Jan 2027, compliance by 19 Jul 2027. The **Security Rule** cybersecurity proposal of 6 Jan 2025 (90 FR 898) is not final. | [Privacy final rule](https://www.federalregister.gov/documents/2026/11/19/2026-23429/hipaa-privacy-rule-changes-to-support-coordinated-care-and-individual-engagement-and-reduce) · [Security Rule proposal](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information) | [HIPAA](../03-compliance/00-hipaa.md) · [Security review](../10-sa-craft/02-security-review.md) |
| **HIPAA claims attachments and electronic signatures** | Final rule CMS-0053-F published 24 Mar 2026: effective 26 May 2026, compliance by 26 May 2028. | [Federal Register text on govinfo](https://www.govinfo.gov/content/pkg/FR-2026-03-24/html/2026-05676.htm) | [CDA, X12 and claims](../02-interoperability/09-cda-x12-claims.md) |
| **FDA software and AI guidance** | Predetermined change control plan (PCCP) guidance for AI-enabled device software: final, August 2025. Clinical decision support software guidance: final, January 2026. Computer Software Assurance guidance: final, February 2026, superseding the version of 24 Sep 2025. | FDA guidance pages for [PCCP](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence), [CDS](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) and [CSA](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/computer-software-assurance-production-and-quality-management-system-software) | [FDA SaMD](../06-ai-ml/05-fda-samd.md) · [GxP and Part 11](../03-compliance/02-gxp-part11.md) |

### Canada

| Topic | State as of December 2026 | Re-check at | Chapters affected |
| --- | --- | --- | --- |
| **Bill S-5** (Connected Care for Canadians Act) | Would require interoperability of health IT and prohibit data blocking. Passed the Senate on 26 May 2026 and was in House of Commons committee as of 9 Dec 2026; not law. | [LEGISinfo: Bill S-5](https://www.parl.ca/LegisInfo/en/bill/45-1/s-5) | [Canadian HLS architecture](../02-interoperability/17-canadian-hls-architecture.md) · [FHIR profiles](../02-interoperability/06-fhir-profiles-us-ca.md) |
| **Bill C-36** (Protecting Privacy and Consumer Data Act) | Introduced 15 Jun 2026; would replace Part 1 of PIPEDA. Not law. | [LEGISinfo: Bill C-36](https://www.parl.ca/legisinfo/en/bill/45-1/c-36) | [Regional compliance](../03-compliance/05-regional-compliance.md) |
| **Provincial privacy and health-privacy laws** | PHIPA, Alberta's Health Information Act, Quebec's Law 25 and others differ by province. Confirm the in-force text for each province you serve. | [Ontario IPC](https://www.ipc.on.ca/) · [Quebec CAI](https://www.cai.gouv.qc.ca/) · the province's commissioner | [Regional compliance](../03-compliance/05-regional-compliance.md) |

### European Union

| Topic | State as of December 2026 | Re-check at | Chapters affected |
| --- | --- | --- | --- |
| **EU AI Act** | Amended by Regulation (EU) 2026/1744 (the "AI Omnibus"). High-risk obligations now apply from 2 Dec 2027 for Annex III use cases and from 2 Aug 2028 for AI in Annex I regulated products, which include medical devices. | [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) | [EU AI Act](../06-ai-ml/06-eu-ai-act.md) |
| **European Health Data Space** | In force since 26 Mar 2025. Key implementing acts are due by March 2027. The first priority data categories and most secondary-use rules apply from March 2029; the second group follows in March 2031. | [Commission EHDS page](https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space-regulation-ehds_en) | [Regional compliance](../03-compliance/05-regional-compliance.md) · [GDPR and residency](../03-compliance/03-gdpr-residency.md) |

### Standards and frameworks

| Topic | State as of December 2026 | Re-check at | Chapters affected |
| --- | --- | --- | --- |
| **FHIR core** | R4 (4.0.1) is what mandates and most servers target. R5 (5.0.0, March 2023) is the current published version and is trial-use. R6 is in its second full normative ballot (6.0.0-ballot5) and has no final release. | [FHIR version history](https://hl7.org/fhir/history.html) · [R6 ballot introduction](https://hl7.org/fhir/6.0.0-ballot5/ballot-intro.html) | [FHIR](../02-interoperability/01-fhir.md) · [FHIR version migration](../02-interoperability/15-fhir-version-migration.md) |
| **OMOP CDM** | v5.5 was released on 25 Aug 2026. The last patch of the previous line is 5.4.3 (August 2026). | [OHDSI CommonDataModel releases](https://github.com/OHDSI/CommonDataModel/releases) | [OMOP CDM](../02-interoperability/04-omop-cdm.md) · [OMOP on cloud](../05-data-platforms/01-omop-on-cloud.md) |
| **AI risk frameworks** | NIST released a draft version 2.0 of its AI Risk Management Framework, titled *Super Intelligence Risk Management Framework* (SI RMF 2.0), on 9 Dec 2026, open for comment until 8 Feb 2027; version 1.0 is still the published one. OWASP publishes a 2026 edition of the LLM Top 10 and a separate agentic Top 10. | [NIST framework page](https://www.nist.gov/itl/ai-risk-management-framework) · [OWASP GenAI Security Project](https://genai.owasp.org/llm-top-10/) | [AI risk and mitigation](../06-ai-ml/08-ai-risk-mitigation.md) · [AI security](../06-ai-ml/11-ai-security-threat-modeling.md) |

### Cloud service lifecycle

Cloud services are the fastest-moving facts in the book. Each vendor row gives one confirmed example of the kind of change to look for; the vendor chapters hold the full status tables.

| Vendor | Example confirmed in December 2026 | Re-check at | Chapters affected |
| --- | --- | --- | --- |
| **AWS** | HealthOmics variant stores and annotation stores have been closed to new customers since 7 Nov 2025. | [HealthOmics availability change](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html) | [AWS](../04-cloud-platforms/01-aws.md) · [HealthOmics](../07-genomics/01-healthomics.md) |
| **Google Cloud** | The Healthcare Natural Language API was deprecated on 27 May 2025; Google points to Gemini models instead. | [Cloud Healthcare API deprecations](https://docs.cloud.google.com/healthcare-api/docs/deprecations) | [Google Cloud](../04-cloud-platforms/02-gcp.md) · [Clinical NLP](../06-ai-ml/00-clinical-nlp.md) |
| **Microsoft Azure** | Azure API for FHIR is retired (Azure Government follows on 29 Oct 2027). Deprecation of the MedTech service began on 3 May 2025. | [Azure API for FHIR overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/azure-api-for-fhir/overview) · [MedTech service overview](https://learn.microsoft.com/en-us/azure/healthcare-apis/iot/overview) | [Azure](../04-cloud-platforms/03-azure.md) |
| **Databricks, Snowflake, NVIDIA** | Product and feature names change several times a year. Treat every name in the book as dated. | Each vendor's release notes, linked from its chapter | [Databricks](../04-cloud-platforms/04-databricks.md) · [Snowflake](../04-cloud-platforms/05-snowflake.md) · [NVIDIA](../04-cloud-platforms/07-nvidia.md) |

## Which parts age fastest

Re-check these first when you are short of time:

- **Part 4, cloud platforms.** Service status changes without a rulemaking calendar to warn you.
- **Part 6, AI and ML.** Regulation, guidance and security frameworks all moved during 2026.
- **Part 3, compliance,** and the regulatory chapters of **Part 2, interoperability.** Rules change less often, but each change has a compliance date that a design must meet.

Parts on architecture method and craft (Parts 1 and 10) age slowly, except where they cite a rule or a product.

## Reporting stale content

Spotted something out of date? The materials are proprietary (see the [LICENSE](../../LICENSE)), but corrections are welcome: see [Contributing](../../CONTRIBUTING.md). Cite a primary source so the fix can be verified quickly.
