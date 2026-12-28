# GDPR & data residency

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Decide whether GDPR applies to a system, and whether your organisation is a controller or a processor.
- Explain why health data needs a lawful basis *plus* an Article 9 condition, and why some conditions depend on national law.
- State the GDPR breach-notification duties and what encryption changes.
- Design for data residency and cross-border transfer constraints, and record them in a transfer inventory.

## Why GDPR matters for HLS

The EU **General Data Protection Regulation (GDPR)** governs personal data across the whole economy. It is broader than [HIPAA](./00-hipaa.md): HIPAA covers PHI held by covered entities and business associates; GDPR covers *all* personal data and gives individuals rights of access, erasure, portability and objection. Health data sits in its most protected category. The UK has its own near-identical UK GDPR ([regional compliance](./05-regional-compliance.md)).

### When it applies (Article 3)

GDPR applies in three situations:

- You have an **establishment in the EU** and process personal data in the context of its activities, wherever the processing happens.
- You are outside the EU but **offer goods or services to people in the EU**, paid or free.
- You are outside the EU but **monitor the behaviour** of people in the EU.

The test is about people *in* the Union, not citizenship. A US telehealth company that markets to patients in France is in scope; a US hospital that happens to treat a French tourist in Boston generally is not. A non-EU organisation caught by the second or third test must normally appoint a representative in the EU (Article 27); the exemption for occasional processing does not cover large-scale health data.

### Controller or processor (Articles 4 and 28)

| Role | Definition | Typical HLS examples |
| --- | --- | --- |
| **Controller** | Decides the purposes and means of processing | Hospital, trial sponsor, insurer, a direct-to-consumer health app company |
| **Processor** | Processes personal data on behalf of a controller | Cloud provider, EHR or analytics SaaS vendor, contract research organisation acting on instructions |
| **Sub-processor** | A processor engaged by another processor | The SaaS vendor's cloud host or support tooling provider |

The roles are decided by what you actually do, not by the contract's label. A vendor that reuses customer data for its own product analytics or model training has become a controller for that use and needs its own legal basis.

A processor works under a contract (Article 28) that must bind it to: process only on the controller's documented instructions, including for transfers outside the EU; keep staff under confidentiality; apply security measures; engage sub-processors only with the controller's authorisation and pass the same duties down; help with data-subject requests, breach handling and impact assessments; delete or return data at the end; and allow audits. This is the GDPR counterpart of a HIPAA business associate agreement, and enterprise customers will send theirs.

## Health data is a "special category"

Under **Article 9**, data concerning health, genetic data, and biometric data used to identify a person are **special categories** whose processing is prohibited by default. To process them you need two layers:

```mermaid
flowchart TB
  L1["Layer 1: Article 6 lawful basis<br/>(consent, contract, legal obligation,<br/>vital interests, public task,<br/>legitimate interests)"] --> OK
  L2["Layer 2: Article 9(2) condition<br/>(explicit consent, health or social care,<br/>public health, scientific research)"] --> OK
  OK["Lawful processing of health data"]
```

The Article 9(2) conditions used most in HLS:

- **(a) Explicit consent** for one or more specified purposes. A higher bar than ordinary consent, and it can be withdrawn.
- **(h) Health or social care**: preventive medicine, diagnosis, care, treatment, and management of health systems. It applies only *on the basis of Union or member-state law, or under a contract with a health professional*, and only when the data is handled by or under a professional bound by secrecy (Article 9(3)).
- **(i) Public health**, such as cross-border health threats and the safety of medicines and devices, *on the basis of Union or member-state law*.
- **(j) Scientific research** under Article 89(1) safeguards, *based on Union or member-state law*.

The italics matter. Conditions (h), (i) and (j) are not free-standing permissions. Each needs a law behind it, so whether research without consent is possible, and on what terms, differs between Germany, France, the Netherlands and every other member state. Article 9(4) also lets member states add further conditions for health, genetic and biometric data. "GDPR-compliant" is therefore incomplete until you name the country.

> **Do not default to consent.** For clinical care, (h) is usually the right condition. For research, check whether national law supports (j); if it does not, explicit consent may be the only route. Consent is fragile for systems that must keep operating, because it can be withdrawn.

## Required safeguards

- **Data Protection Impact Assessment (DPIA).** Required before large-scale processing of special-category data (Article 35(3)(b)). Do it during design, with the architecture diagrams as input.
- **Data protection officer.** Required when a controller's or processor's core activities are large-scale processing of special categories (Article 37(1)(c)). Most health-data vendors qualify.
- **Pseudonymisation.** Replacing direct identifiers with keys held separately under technical and organisational controls. GDPR names it as a safeguard, including for research (Article 89(1)).
- **Data minimisation, purpose limitation, encryption** at rest and in transit.
- **Data protection by design and by default (Article 25).** Build these measures into the design, and by default process only the data each purpose needs.
- **Records of processing activities (Article 30).** Keep a register of purposes, data categories, recipients, transfers and retention. The small-organisation exemption does not cover health data.
- **Rights requests (Article 12(3)).** Answer within one month of receipt, extendable by two further months for complex or numerous requests. The system must be able to find, export and act on one person's data in that time.

Fines (Article 83) reach EUR 10 million or 2% of worldwide annual turnover for duties such as Articles 25, 30 and 33, and EUR 20 million or 4% for breaches of the principles, Article 9, data-subject rights or the transfer rules, whichever amount is higher in each case.

**Is pseudonymised data still personal data?** For the party that holds the key, yes. For a recipient, it depends. In *EDPS v SRB* (Case C-413/23 P, 4 September 2025) the EU Court of Justice rejected the view that pseudonymised data is always personal data for everyone: it is not personal data for a recipient who has no means reasonably likely to be used to re-identify the individuals, while it remains personal data for the controller that pseudonymised it. In practice, treat pseudonymised health data as personal data unless you can document why your recipient cannot re-identify, and expect regulators to test that claim hard for rich clinical or genomic records. See [De-identification and consent](./04-deidentification-consent.md).

## Breach notification (Articles 33 and 34)

| Who | Whom | When |
| --- | --- | --- |
| Processor | The controller | Without undue delay after becoming aware |
| Controller | The supervisory authority | Without undue delay and, where feasible, within 72 hours of becoming aware, unless the breach is unlikely to result in a risk to individuals. A later notice must give reasons for the delay |
| Controller | The affected individuals | Without undue delay, when the breach is likely to result in a high risk to them |

Two design points. The controller must document every breach, notifiable or not. And notice to individuals is not required where the affected data was unintelligible to anyone not authorised to read it, for example through encryption (Article 34(3)(a)). The 72-hour clock is far shorter than HIPAA's 60 days, so a system serving both follows the GDPR timeline. Health providers in scope of NIS2 also owe a 24-hour early warning for significant cyber incidents ([regional compliance](./05-regional-compliance.md)).

**Pending changes.** The Commission's Digital Omnibus proposal (November 2025) would amend the definition of personal data and Article 33, including a 96-hour deadline and a high-risk threshold for notifying the authority. It is still a proposal. The Council's [negotiating mandate of 21 October 2026](https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-eu-council-establishes-position) keeps the current definition but would add an Article 25a, under which pseudonymised data is not personal data for a recipient who cannot identify the person. It also supports the 96-hour deadline and high-risk threshold for notifying the authority. Parliament has not adopted its position. Design to the current text.

## Data residency and cross-border transfers

GDPR does not require data to stay in the EU. It restricts **transfers** to countries outside the EU/EEA unless a transfer mechanism applies. Storage in the EU does not settle the question: making data available to another organisation outside the EU, including by remote access, is a transfer. A controller's own employee logging in while travelling is not ([EDPB Guidelines 05/2021](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052021-interplay-between-application-article-3_en)).

```mermaid
flowchart TB
  EU["Personal data in the EU or EEA"]
  EU -->|"Adequacy decision (Article 45)"| OK1["Allowed, no extra safeguard"]
  EU -->|"SCCs or BCRs (Article 46)<br/>plus transfer risk assessment"| OK2["Allowed with safeguards"]
  EU -->|"Article 49 derogation"| OK3["Narrow, case by case"]
  EU -->|"None of these"| Block["Not allowed"]
```

- **Adequacy decisions.** The Commission has found certain countries adequate, including the UK (decisions renewed in December 2025, running to 27 December 2031), Switzerland and Japan, and US organisations certified under the **EU-US Data Privacy Framework**. The EU General Court upheld the framework on 3 September 2025; an appeal to the Court of Justice (Case C-703/25 P) is pending as of December 2026. The risk rose on 29 June 2026, when the US Supreme Court held in *Trump v. Slaughter* that the President may remove FTC commissioners at will: the adequacy decision relies on independent FTC enforcement, and the EDPB has asked the Commission to assess the effect. The decision stays in force unless the Commission or the Court changes it. Two earlier US frameworks were struck down, so have SCCs ready as a fallback.
- **Standard Contractual Clauses (SCCs)**, with a transfer impact assessment of the destination country's laws.
- **Binding Corporate Rules (BCRs)** for transfers inside a corporate group.
- **Article 49 derogations**, such as explicit consent to a specific transfer. These are exceptions for occasional transfers, not a basis for routine operations.

Member-state law or a customer contract can go further and require storage in-country, which is true residency. Public-sector health buyers often do.

## Worked example: a transfer inventory

A US analytics vendor signs a German hospital group. The hospital is the controller and the vendor a processor. The team lists every flow that touches personal data:

| Flow | Data | Where it runs | Transfer? | Mechanism or fix |
| --- | --- | --- | --- | --- |
| Hospital makes its data available to the US vendor | Everything the vendor processes | Wherever it is hosted | **Yes** | Vendor's DPF certification, or SCCs (controller to processor) with a transfer impact assessment. Or contract through an EU entity and give the US parent no access |
| Primary database and object store | Pseudonymised encounters | Cloud region in Frankfurt | Covered by row 1 | Region pinned in IaC and enforced by policy. Pinning does not remove row 1 |
| Application logs | User IDs, sometimes patient IDs in URLs | US-hosted logging service | **Yes** (onward, to a sub-processor) | Move to an EU instance; strip identifiers from paths |
| Backups | Full copy | Second EU region | Covered by row 1 | Cross-region replication limited to EU regions |
| Support access | Engineers in the US viewing production | Remote access from the US | **Yes** | Mechanism from row 1 plus just-in-time, logged access to masked data. An EU-based support rota reduces exposure but does not replace the mechanism while a US company is the processor |
| Cloud provider control plane | Resource metadata, not patient data | Global | Check | Review the provider's data-processing terms; keep identifiers out of resource names and tags |
| Product analytics for the vendor's roadmap | Usage events | Vendor's own US warehouse | **Yes**, and a role change | The vendor is a controller here; needs its own basis, or remove personal data from events |

The first row is the one teams miss. A US processor receives the data in the legal sense even if every byte stays in Frankfurt ([EDPB Guidelines 05/2021](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052021-interplay-between-application-article-3_en), Example 5). Region pinning still matters, because it limits what is exposed outside the EU. The inventory becomes an annex to the processing contract and an input to the hospital's DPIA.

## Architectural implications

- **Pin data to a region and enforce it.** Use organisation-level policies that deny resource creation outside approved regions. A convention in a wiki is not enough.
- **Watch the hidden hops**: logging, monitoring, support access, backups, CI artefacts, and managed-service control planes.
- **Check member-state law** for the specific country and data type.
- **Know the limits of erasure and portability.** Erasure does not apply where processing is needed to comply with a legal obligation (such as keeping medical records), for public health, for research or archiving that erasure would seriously impair, or for legal claims (Article 17(3)). Portability covers only data the person provided, processed by automated means on the basis of consent or a contract (Article 20(1)). Do not build a delete button that destroys records you must keep.
- **Make individual rights implementable.** Erasure and portability are hard when personal data is spread across immutable backups and an analytics warehouse. Keep a subject index, define how erasure propagates, and decide how backups age out.
- **Know when rights are limited.** For research, Union or member-state law may restrict some rights where exercising them would seriously impair the research (Article 89(2)). That is a national-law question again.
- **Trade-off:** strict in-region operation, through an EU contracting entity with EU-only support, costs more and removes follow-the-sun operations. Relying on SCCs keeps global operations but adds assessment work and legal risk if the destination's laws change.

## Lab

No lab repository is attached to this chapter. Use this self-contained exercise: draw the data-flow diagram of a system you know and build its transfer inventory using the table above. For each row marked as a transfer, name the mechanism or the redesign. Then write the two-sentence answer you would give a hospital's data protection officer who asks, "Is any patient data ever accessible from outside the EU?"

## Design guidance

- Settle **role** (controller or processor) and **territorial scope** before discussing controls.
- Name the **Article 6 basis, the Article 9 condition, and the national law** behind it for each processing purpose.
- Run the incident process on the **72-hour** clock, and make sure a processor's "without undue delay" duty to the controller is a contractual number of hours.
- Treat **pseudonymised data as personal data by default**; document any exception per recipient.
- Keep the **transfer inventory** current and review it whenever a tool, vendor or support model changes.

## Check yourself

1. A US company offers a symptom-tracking app in EU app stores. Which Article 3 test brings it under GDPR?
2. A digital-health app processes EU users' symptom data. Which two layers must it satisfy, and why is an Article 6 basis alone not enough?
3. Why can a research project that is lawful under Article 9(2)(j) in one member state be unlawful in another?
4. A processor discovers a breach on Friday evening. What must it do, and what clock then applies to the controller?
5. After *EDPS v SRB*, is pseudonymised data always personal data? For whom does the answer differ?
6. EU patient data sits in an EU region, but logs ship to a US-hosted service. What is the problem and how do you fix it?
7. Why is vendor product analytics on customer data a role question as well as a transfer question?

## Further reading

- GDPR text: [Article 3](https://gdpr-info.eu/art-3-gdpr/) · [Article 9](https://gdpr-info.eu/art-9-gdpr/) · [Article 12](https://gdpr-info.eu/art-12-gdpr/) · [Article 25](https://gdpr-info.eu/art-25-gdpr/) · [Article 30](https://gdpr-info.eu/art-30-gdpr/) · [Article 83](https://gdpr-info.eu/art-83-gdpr/) · [Article 28](https://gdpr-info.eu/art-28-gdpr/) · [Article 33](https://gdpr-info.eu/art-33-gdpr/) · [Article 34](https://gdpr-info.eu/art-34-gdpr/) · [Article 89](https://gdpr-info.eu/art-89-gdpr/)
- [CJEU, Case C-413/23 P, EDPS v SRB (Official Journal notice)](https://eur-lex.europa.eu/eli/C/2025/5551/oj/eng)
- [EDPB Guidelines 05/2021 on what counts as a transfer](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052021-interplay-between-application-article-3_en)
- [Faegre Drinker: Trump v. Slaughter and the Data Privacy Framework](https://www.faegredrinker.com/en/insights/publications/2026/9/trump-v-slaughter-implications-of-the-us-supreme-court-ruling-for-eu-us-data-transfers-and-the-data-privacy-framework)
- [European Commission: adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)
- [European Data Protection Board: guidelines and recommendations](https://www.edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en)
