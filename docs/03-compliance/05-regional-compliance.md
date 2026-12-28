# Regional compliance: US, Canada, Europe & APAC

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Name the governing privacy law and the health-specific layer in the US, Canada, the EU, the UK, Japan, Australia and Singapore.
- Tell a privacy regulator from a product regulator in each market.
- Reason about data residency and cross-border constraints per jurisdiction.
- Build a per-jurisdiction breach-notification matrix for a multi-region system.

## Jurisdiction follows the data subject, not your data centre

Which laws bind you depends on **where the patients and users are**, not where your company or cloud region sits. A US-built app serving EU residents is bound by GDPR; a system serving Canadians is bound by Canadian law. A multi-jurisdiction system must satisfy **all** applicable regimes at once. This chapter is the regional map. The deep dives are [HIPAA](./00-hipaa.md) and [GDPR](./03-gdpr-residency.md); the triage that decides which regimes apply is the [compliance decision guide](./06-compliance-decision-guide.md).

```mermaid
flowchart TB
  Where["Where are the data subjects?"]
  Where --> US["United States<br/>HIPAA, 42 CFR Part 2, FTC rules,<br/>state laws"]
  Where --> CA["Canada<br/>PIPEDA or provincial law,<br/>provincial health-privacy laws"]
  Where --> EU["EU and EEA<br/>GDPR Article 9, member-state law,<br/>NIS2, European Health Data Space"]
  Where --> UK["United Kingdom<br/>UK GDPR, Data Protection Act 2018,<br/>NHS DSPT"]
  Where --> JP["Japan<br/>APPI"]
  Where --> AU["Australia<br/>Privacy Act 1988,<br/>My Health Records Act"]
  Where --> SG["Singapore<br/>PDPA, Health Information Act"]
  US --> All["Apply every regime that matches.<br/>They add up, they do not replace each other"]
  CA --> All
  EU --> All
  UK --> All
  JP --> All
  AU --> All
  SG --> All
```

## United States

The US has **no single national health-privacy law**. It is a federal floor plus sectoral and state layers:

- **HIPAA** (with **HITECH**) is the federal baseline for PHI held by covered entities and business associates. It does not reach health data held by anyone else. See [HIPAA](./00-hipaa.md).
- **FTC Health Breach Notification Rule** (16 CFR Part 318) and the FTC Act cover consumer health apps and personal health records outside HIPAA.
- **42 CFR Part 2** gives stricter protection to substance-use-disorder treatment records. See [Behavioral health data architecture](./07-behavioral-health-data.md).
- **State laws.** CCPA/CPRA in California and a growing set of state privacy laws. Some target health data directly, such as **Washington's My Health My Data Act**, which covers consumer health data outside HIPAA. State law can be stricter than HIPAA.
- **Interoperability mandates.** CMS and ONC rules and **TEFCA** shape how data must be made available. **CMS-0057-F** adds payer FHIR and prior-authorisation APIs with an API compliance date of 1 January 2027. See [FHIR](../02-interoperability/01-fhir.md) and [Document and claims standards](../02-interoperability/09-cda-x12-claims.md).
- **AI in certified health IT.** ONC's HTI-1 rule required certified health IT that supplies predictive decision support to expose "source attributes" about each model and to apply risk management. The **HTI-5 final rule** (published 28 October 2026, effective 28 December 2026) removed both requirements. For providers that receive federal funds, the Section 1557 rule (45 CFR 92.210) still prohibits discrimination through patient care decision support tools. See [MLOps and model governance](../06-ai-ml/04-mlops-governance.md).

**Design implication:** HIPAA is necessary but not sufficient. Check entity status first, then the states you operate in, then whether substance-use or consumer-health data brings stricter rules.

## Canada

Canada layers federal and provincial law, with real data-residency sensitivity:

- **PIPEDA** is the federal private-sector privacy law for commercial activity. It is a general privacy baseline, not a health law. A breach that creates a real risk of significant harm must be reported to the Privacy Commissioner and to the affected individuals as soon as feasible, and a record of every breach kept for 24 months.
- **Pending reform.** Bill C-36, the Protecting Privacy and Consumer Data Act, was introduced on 15 June 2026 and would replace Part 1 of PIPEDA. It adds higher penalties, a private right of action and rules for automated decision systems. Unlike the earlier Bill C-27 it contains no AI act. It is a bill, not law: check its stage on LEGISinfo before relying on it.
- **Provincial private-sector laws** judged substantially similar (Quebec's Law 25, the PIPA statutes in BC and Alberta) displace PIPEDA within the province. Law 25 brought GDPR-like duties: consent, breach reporting, privacy impact assessments.
- **Provincial health-privacy laws** govern custodians of health information: PHIPA in Ontario, the Health Information Act in Alberta, and equivalents elsewhere.
- **Data residency.** Some public-sector and health contexts require or expect data to stay in Canada. Requirements have relaxed in places and vary by province and by contract, so confirm each one.
- **Interoperability.** Canada Health Infoway drives pan-Canadian standards, increasingly on FHIR.

**Design implication:** identify the province and whether public-sector or health-custodian rules apply; plan for in-Canada residency unless you have confirmed it is not required. See [Canadian HLS architecture](../02-interoperability/17-canadian-hls-architecture.md).

## European Union / EEA

- **GDPR.** Health data is a special category under Article 9, needing a lawful basis *and* an Article 9 condition. See [GDPR and data residency](./03-gdpr-residency.md).
- **Member-state law.** GDPR lets each country add conditions for health, genetic and research data. "GDPR-compliant" is not enough until you have checked the country.
- **NIS2** (Directive (EU) 2022/2555) is the cybersecurity law that runs beside GDPR. Healthcare providers are among its listed sectors, broadly from medium size upwards. For a significant incident an in-scope entity owes its national CSIRT or competent authority an early warning within **24 hours** of becoming aware, an incident notification within 72 hours and a final report within one month of that notification (Article 23(4)). It applies through national law (Germany's has been in force since 6 December 2025), so check each state's transposition. It also requires supply-chain security, so expect hospital customers to pass duties into your contract. A SaaS or managed-service vendor can itself be in scope, as a cloud computing service provider or a managed service provider (both Annex I).
- **European Health Data Space (EHDS).** The regulation entered into force on 26 March 2025 and phases in. The Commission is due to adopt the main implementing acts by March 2027. From March 2029, exchange of the first priority categories (patient summaries, ePrescriptions and eDispensations) applies in all member states, and the secondary-use rules start for most data categories. From March 2031 the second group follows (medical images, lab results, hospital discharge reports), and secondary use extends to the remaining categories such as genomic data. Secondary use needs a permit from a health data access body.
- **EU AI Act.** High-risk obligations now apply from 2 December 2027 (Annex III systems) and 2 August 2028 (AI in Annex I products such as medical devices), after the 2026 Digital Omnibus on AI. See [EU AI Act](../06-ai-ml/06-eu-ai-act.md).

**Design implication:** GDPR Article 9, plus the health-data law of each member state you serve, plus NIS2 incident reporting where you or your customer are in scope. Treat EHDS as a plan-now, comply-later driver for data models and export formats.

## United Kingdom

The UK runs its own regime, close to EU GDPR but legally separate:

- **UK GDPR and the Data Protection Act 2018**, amended by the Data (Use and Access) Act 2025. The European Commission renewed its adequacy decisions for the UK on 19 December 2025; they run until 27 December 2031. EU-to-UK transfers therefore need no extra safeguard for now.
- **NHS Data Security and Protection Toolkit (DSPT).** An annual self-assessment for every organisation with access to NHS patient data or systems, due by 30 June. Since September 2024, NHS trusts, integrated care boards, commissioning support units and arm's-length bodies complete a version aligned to the NCSC **Cyber Assessment Framework (CAF)**, with an independent audit of the self-assessment. **IT suppliers are not on the CAF-aligned version**: for 2026-27 they still complete the standards-based (non-CAF) assessment. The toolkit maps those controls nationally to a CAF profile, so the two versions describe the same outcomes at different depth.
- **NHS standards.** NHS England increasingly expects FHIR UK Core, the UK's national FHIR profile set, for new digital services.
- **Cyber Security and Resilience Bill.** Both Houses [agreed the final text](https://www.pinsentmasons.com/out-law/news/uk-nis-updated-new-cyber-law-finalised) on 14 December 2026; it was awaiting Royal Assent in mid-December. It brings medium and large managed service providers into the NIS regime, with most duties waiting for secondary legislation. Check whether your support or hosting services put you in scope.

**Design implication:** if you supply software that touches NHS data, DSPT is a contract gate. Budget for the supplier assessment each year, and expect your NHS customers to ask for evidence that supports their own CAF outcomes.

## APAC: Japan, Australia, Singapore

APAC has no regional framework. Each market has its own privacy law and its own product regulator, and the two must not be confused.

- **Japan.** The privacy law is the **Act on the Protection of Personal Information (APPI)**, enforced by the Personal Information Protection Commission (PPC). Medical history is "special care-required personal information", which in general needs the person's consent to acquire. Amendments promulgated on 17 July 2026 (Act No. 56 of 2026) add an administrative surcharge, rules for children's and biometric data, and wider exceptions for statistical use including AI training; the main changes take effect on a date to be set, no later than 17 July 2028. Secondary use of anonymised medical data has its own statute (the Next Generation Medical Infrastructure Act). A leak involving medical history is reportable to the PPC whatever the number of people: a preliminary report promptly (generally within 3 to 5 days), a final report within 30 days (60 if a wrongful act such as an attack may have caused it), and notice to the individuals. An entrusted processor can meet its reporting duty by notifying the business that entrusted the data. The **PMDA** is the drug and device regulator, not a privacy authority.
- **Australia.** The privacy law is the **Privacy Act 1988** with its Australian Privacy Principles, enforced by the OAIC. Health information is sensitive information, and health service providers are covered whatever their turnover. Under the Notifiable Data Breaches scheme, a suspected breach is assessed expeditiously, taking all reasonable steps to finish within 30 days. Once there are reasonable grounds to believe the breach is eligible (serious harm is likely), the OAIC and affected people are told as soon as practicable; the 30 days are not a grace period. From 10 December 2026, privacy policies must also [disclose automated decision-making](https://www.allens.com.au/insights-news/insights/2026/10/mandatory-automated-decision-making-disclosure-requirements-are-coming-key-takeaways-from-the-oaic-guidance/) that uses personal information and could significantly affect a person's rights or interests (APP 1.7 to 1.9). Since 1 July 2026, pathology and diagnostic imaging reports (not images) must be [shared with My Health Record by default](https://www.legislation.gov.au/F2025L01569/asmade/2025-12-12/text/original/epub/OEBPS/document_1/document_1.html), with limited exceptions. The **My Health Records Act 2012** and **Healthcare Identifiers Act 2010** govern the national record and identifiers. The **TGA** regulates medical devices, including software.
- **Singapore.** The **PDPA** is the general privacy law. A notifiable breach (significant harm, or 500 or more people) must be reported to the PDPC within 3 calendar days of being assessed as notifiable. The **Health Information Act** passed Parliament on 12 January 2026. It makes contribution to the National Electronic Health Record (NEHR) mandatory for licensed providers and sets cybersecurity and data security duties. Under MOH's implementation guidance, a notifiable incident must be reported to MOH **within 2 hours of that assessment**, with a detailed report within 14 days. It phases in: NEHR access provisions from 4 January 2027, then contribution and security duties by provider group from September 2027 to March 2030.

**Design implication:** treat each APAC market as its own exercise. For Singapore, the two-hour window applies to regulated healthcare entities once their batch is in force; the general PDPA clock is three days. Either way, the assessment step has to be fast.

## Side-by-side

| | United States | Canada | EU / EEA | UK | Japan | Australia | Singapore |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Core privacy law | HIPAA; FTC rules; state laws | PIPEDA or provincial law | GDPR | UK GDPR, DPA 2018 | APPI | Privacy Act 1988 | PDPA |
| Health layer | 42 CFR Part 2 | PHIPA and other provincial acts | Member-state law, EHDS, NIS2 | NHS DSPT | Anonymised medical data act | My Health Records Act | Health Information Act |
| Residency | No federal mandate | Often in-Canada by sector | Transfers need safeguards | Adequacy with EU to 2031 | Transfer rules in APPI | Cross-border principle in APPs | Transfer rules in PDPA |
| Regulator breach clock | 60 days at most (HIPAA); state laws can be 30 days or less | As soon as feasible | 72 hours (GDPR); 24-hour early warning (NIS2) | 72 hours | 3 to 5 days, final in 30 (60) days | As soon as practicable; assessment within 30 days | 3 days (PDPC); 2 hours (MOH, phased) |
| Product regulator | FDA | Health Canada | Notified bodies under MDR and IVDR | MHRA | PMDA | TGA | HSA |

## Worked example: one incident, five clocks

A remote-monitoring vendor serves a US hospital (as a business associate), an Ontario clinic, a German hospital, an NHS trust and a Singapore clinic group. On Monday at 09:00 UTC it confirms that an attacker read one shared database.

| Jurisdiction | The vendor's role | Who it tells | Clock |
| --- | --- | --- | --- |
| US | Business associate | The hospital, which then notifies individuals and HHS; state law may add the attorney general | 60 days at most under HIPAA; state laws can be shorter; the BAA will say far less |
| Ontario | Agent of the custodian | The clinic; the custodian handles notice under PHIPA | Per contract and PHIPA |
| Germany | Processor | The hospital (controller), without undue delay; the hospital tells its data protection authority and, if the incident is significant under NIS2, the BSI | 72 hours (GDPR); 24-hour early warning (NIS2), both from the hospital's awareness |
| UK | Processor | The NHS trust, which reports to the ICO under UK GDPR | 72 hours for the controller |
| Singapore | Data intermediary | The clinic group, without undue delay; it notifies the PDPC (PDPA) and, in future under the HIA, MOH | PDPC: 3 calendar days from assessing the breach as notifiable. Future, September 2027 at the earliest: MOH within 2 hours of that assessment, full report in 14 days |

The shortest clock sets the design, including one that is not yet in force. To give the Singapore customer a usable report once the 2-hour duty applies, the vendor needs tenant-scoped audit logs that answer "whose records were read" in minutes, a named on-call decision-maker, and pre-agreed notice templates. A shared database also means one incident triggers every regime at once. Per-region data stores would have limited this incident to one row of the table.

State breach statutes apply beside HIPAA. California, for example, has required notice to affected residents within 30 calendar days since 1 January 2026, with limited exceptions, and a sample notice to the attorney general when more than 500 residents are affected. Check every state where the patients live, including how its law treats HIPAA-covered entities.

## Designing for multiple jurisdictions

1. **Map data subjects to regimes.** List every jurisdiction you serve and the laws each one triggers.
2. **Pin residency.** Deploy each population's data into the required region and keep it there. Watch the hidden hops: logs, backups, support access and control planes, as covered in [GDPR and data residency](./03-gdpr-residency.md).
3. **Use the strictest control for security, and map everything else.** Encryption and access control can follow the strictest regime. Consent, residency, breach clocks and individual rights differ in kind and need a per-regime table.
4. **Make individual rights real.** Access, erasure and portability differ by regime, and each needs a working technical path.
5. **Re-verify on a schedule.** EHDS phase-in, new US state laws, Canada's Bill C-36, the UK's cyber security reforms, Japan's APPI amendments and Singapore's phased Health Information Act all move within the life of one platform.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: take the incident table above and add two rows, for a Japanese hospital customer and an Australian telehealth customer. For each, name the law, the regulator, the vendor's likely role, and what you would need to look up before you could state a deadline. Then list three architecture changes that would shrink the table for the next incident.

## Design guidance

- Keep a living **jurisdiction register**: country, law, regulator, breach clock, residency rule, date last verified, source link.
- Separate **privacy regulators** from **product regulators** in every design review. Confusing PMDA or TGA with a privacy authority is a common and costly mistake.
- Prefer **per-region data planes** when you serve regulated healthcare in more than one jurisdiction. The trade-off is higher run cost and harder cross-region analytics, in exchange for a smaller blast radius and simpler residency answers.
- Treat every date in this chapter as volatile. It reflects December 2026.

This reasoning is what the [capstone](../10-sa-craft/03-capstone.md) exercises.

## Check yourself

1. A US company builds a mental-health app used by people in California and Ontario. Name one law from each of three layers (US federal, US state, Canadian) that could apply.
2. What is Japan's general privacy law, who enforces it, and why is the PMDA not the answer?
3. What does EHDS add on top of GDPR, and which data categories come first?
4. Your company supplies software to an NHS trust. Which DSPT version does the trust complete, and which do you complete for 2026-27?
5. In Singapore, which regulator must be told within 3 calendar days, which within 2 hours, and what starts each clock?
6. What did the HTI-5 final rule remove from ONC certification?
7. What is the status of Canada's Bill C-36, and what would it replace?

## Further reading

- [HHS — HIPAA](https://www.hhs.gov/hipaa/index.html) and [16 CFR Part 318 — FTC Health Breach Notification Rule](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-318)
- [HTI-5 final rule, Federal Register, 28 Oct 2026](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity)
- [Office of the Privacy Commissioner of Canada — PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/) and [breach reporting guidance](https://www.priv.gc.ca/en/privacy-topics/business-privacy/breaches-and-safeguards/privacy-breaches-at-your-business/gd_pb_201810/)
- [Bill C-36 on LEGISinfo](https://www.parl.ca/legisinfo/en/bill/45-1/c-36) · [Quebec CAI (Law 25)](https://www.cai.gouv.qc.ca/) · [Ontario IPC (PHIPA)](https://www.ipc.on.ca/)
- [NIS2 Directive (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng) · [Germany's NIS2 implementation (Freshfields)](https://www.freshfields.com/en/our-thinking/blogs/technology-quotient/germany-implements-nis2-what-you-need-to-know-now-102lwz4)
- [Japan PPC: breach reporting (in Japanese)](https://www.ppc.go.jp/personalinfo/legal/leakAction/) · [California SB 446 deadlines (Pillsbury)](https://www.pillsburylaw.com/en/news-and-insights/california-data-breach-notification-requirements.html)
- [European Health Data Space regulation](https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space-regulation-ehds_en) · [European Commission adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)
- [NHS DSPT](https://www.dsptoolkit.nhs.uk/) and [DSPT changes (CAF alignment)](https://www.dsptoolkit.nhs.uk/News/DSPT-Changes) · [FHIR UK Core](https://simplifier.net/hl7fhirukcorer4)
- [Japan PPC — APPI and related rules](https://www.ppc.go.jp/en/legal/) · [Japan PMDA](https://www.pmda.go.jp/english/)
- [Australia Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text) · [OAIC — Notifiable Data Breaches scheme](https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/preventing-preparing-for-and-responding-to-data-breaches/data-breach-preparation-and-response/part-4-notifiable-data-breach-ndb-scheme)
- [Singapore PDPC — when to notify](https://www.pdpc.gov.sg/Report-Data-Breach/Before-You-Report-A-Data-Breach-3/Info) · [Singapore MOH — Health Information Act](https://www.healthinfo.gov.sg/) and [implementation timeline](https://www.healthinfo.gov.sg/implementation-support/)
