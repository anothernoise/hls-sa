# EU AI Act & global AI regulation

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Apply the EU AI Act's two-part test that decides whether medical-device AI is high-risk, and name the healthcare use cases that are high-risk without being devices.
- State the application dates as amended by the 2026 Digital Omnibus, and what already applies today.
- Explain how the AI Act layers onto MDR/IVDR — one conformity assessment, one vigilance process, extra obligations.
- Compare the EU regime with the UK, Canada, US federal rules after HTI-5, and US state law, and design one evidence base that serves all of them.

## Why a second AI regulation chapter

[FDA SaMD/GMLP](./05-fda-samd.md) covers the US device pathway and
[MLOps & model governance](./04-mlops-governance.md) covers US certified-health-IT rules. If
your AI is placed on the market or used in the **EU**, a third regime applies: the **EU AI
Act**, Regulation (EU) 2024/1689. It is a horizontal, cross-sector law, so it reaches both
AI that is a medical device and AI that is not (insurance pricing, eligibility, emergency
triage). The rest of the world has not copied it — the last section shows how different the
other regimes are, which is what makes a "global" health-AI product hard.

Everything date-related below is **as of December 2026**. This is the most volatile chapter
in the section; re-check the [Article 113 timeline](https://artificialintelligenceact.eu/article/113/)
before any launch decision.

## Is it high-risk? Two routes

```mermaid
flowchart TB
  AI["AI system: run both tests"] --> Q1{"Safety component of, or itself,<br/>a product under Annex I law<br/>such as MDR or IVDR?"}
  AI --> Q3{"Listed Annex III use case?"}
  Q1 -->|"Yes"| Q2{"Does that product need third-party<br/>conformity assessment<br/>by a notified body?"}
  Q1 -->|"No"| N1["Not high-risk by Route 1"]
  Q2 -->|"No, self-declared"| N1
  Q2 -->|"Yes"| HR1["HIGH-RISK via Article 6(1)<br/>applies 2 Aug 2028"]
  Q3 -->|"Yes, and no Article 6(3) exemption"| HR2["HIGH-RISK via Article 6(2)<br/>applies 2 Dec 2027"]
  Q3 -->|"No, or exempt"| N2["Not high-risk by Route 2"]
  N1 -.->|"both routes negative"| LOW["Not high-risk<br/>Article 50 transparency may still apply"]
  N2 -.->|"both routes negative"| LOW
```

**Route 1 — product AI, Article 6(1).** Two conditions must *both* hold: (a) the AI is a
safety component of a product, or is itself a product, covered by the harmonisation law in
Annex I (which lists MDR and IVDR); **and** (b) that product must undergo **third-party
conformity assessment**. The second condition matters. MDR classification Rule 11 puts
software that informs diagnostic or therapeutic decisions in class IIa or higher, and
software that monitors physiological processes in IIa or IIb — all of which need a notified
body — but ends with "all other software is classified as class I". A class I,
self-declared software device fails condition (b) and is **not** high-risk by this route.
So "medical-device AI is high-risk" is true for most clinical AI in practice, but it is a
consequence of the device class, not an automatic rule.

The Omnibus also narrowed "safety component": AI used solely for non-safety functions
(user assistance, performance optimisation, convenience) does not qualify, unless its
failure would endanger health or safety.

**Route 2 — use-case AI, Article 6(2) and Annex III.** Healthcare shows up in point 5:
AI used by or for public authorities to decide eligibility for essential public services
*including healthcare*; risk assessment and pricing for **life and health insurance**; and
systems that classify emergency calls or dispatch responders, *including emergency
healthcare patient triage*. Article 6(3) lets a provider argue an Annex III system out of
high-risk if it does not materially influence decisions (for example it performs a narrow
procedural or preparatory task) — but the provider must document that assessment, and a
system that profiles natural persons is always high-risk.

### Worked example: classifying a portfolio

| Product | Device under MDR? | Annex III? | Result | High-risk date |
| --- | --- | --- | --- | --- |
| Sepsis deterioration predictor embedded in the EHR | Yes — Rule 11, at least class IIa, notified body | No | High-risk, Article 6(1) | 2 Aug 2028 |
| Emergency-department triage prioritisation | Yes — Rule 11 | Yes — point 5 emergency triage | High-risk on both routes; follows the MDR conformity procedure | Confirm with counsel which date governs |
| Health-insurer risk-pricing model | No | Yes — point 5 insurance pricing | High-risk, Article 6(2) | 2 Dec 2027 |
| Patient-facing scheduling chatbot | No | No | Not high-risk; must tell people they are talking to AI (Article 50) | Article 50 applies from 2 Aug 2026 |
| Lifestyle-coaching software, class I self-declared | Yes, but no notified body | No | Not high-risk via Article 6(1) | n/a |

The table is the artifact to produce in discovery: one row per AI feature, with the
intended-purpose statement that drives the MDR class. Intended purpose is a product
decision — an ambient scribe that only drafts notes and one that also suggests diagnoses
land in different rows.

## The timeline after the Digital Omnibus

The **Digital Omnibus on AI — Regulation (EU) 2026/1744** — was published in the Official
Journal on 24 July 2026 and entered into force on 27 July 2026, days before the original
high-risk date. It is law, not a proposal.

| Date | What applies |
| --- | --- |
| 1 Aug 2024 | AI Act in force |
| 2 Feb 2025 | Prohibited practices and AI literacy |
| 2 Aug 2025 | General-purpose AI model obligations, governance, penalties |
| 2 Aug 2026 | General application date, including Article 50 transparency duties |
| 2 Dec 2026 | Article 50(2) marking of synthetic content for generative systems already on the market before 2 Aug 2026; new prohibition on AI that generates non-consensual intimate imagery |
| **2 Dec 2027** | **High-risk obligations for Annex III systems** (was 2 Aug 2026) |
| **2 Aug 2028** | **High-risk obligations for Article 6(1) / Annex I products, including MDR/IVDR devices** (was 2 Aug 2027) |
| 2 Aug 2030 | Legacy high-risk systems used by public authorities |

Three things an architect should take from this:

- **Medical-device AI got one more year, not a pass.** The Omnibus moved the dates; it did
  not remove the high-risk obligations.
- **Legacy systems are not exempt forever.** Under Article 111, a high-risk system already
  on the market before the application date is caught once its design changes
  significantly. A model retrain that changes intended purpose or performance claims is
  the usual trigger — check the consolidated text for the exact cut-off.
- **More change is possible.** The Omnibus lets the Commission limit AI Act requirements by
  implementing act where sector law already imposes equivalent ones (medical devices are
  the cited example), and a separate Commission proposal to revise MDR/IVDR — COM(2025)
  1023, procedure 2025/0404(COD) — would move MDR/IVDR to the lighter Annex I Section B.
  That proposal was not confirmed adopted when this chapter was reviewed; verify its status.

## Interplay with MDR/IVDR: one assessment, extra obligations

**One conformity assessment.** Under Article 43(3), a high-risk AI system covered by MDR or
IVDR follows the *sectoral* conformity assessment procedure; the AI Act requirements are
assessed as part of it, and there is no separate "AI Act CE mark". AI Act documentation can
be integrated into the existing technical file and quality management system. The practical
question is whether your notified body is also designated for the AI Act requirements — ask
early. The Commission's [MDCG 2025-6 FAQ](https://health.ec.europa.eu/latest-updates/mdcg-2025-6-faq-interplay-between-medical-devices-regulation-vitro-diagnostic-medical-devices-2025-06-19_en)
is the reference for the overlap.

**What the AI Act adds beyond MDR.** MDR compliance is necessary but not sufficient:

- **Data governance (Article 10)** — documented provenance, representativeness and
  bias examination for training, validation and test sets.
- **Logging (Article 12)** — automatic event recording over the system's lifetime;
  deployers must keep the logs they control for at least six months (Article 26).
- **Human oversight (Article 14)** — the system must be *designed* so a competent person
  can understand, override or stop it; the deployer must assign people with the training
  and authority to do so.
- **Accuracy, robustness and cybersecurity (Article 15)** — see
  [threat-modeling clinical AI](./11-ai-security-threat-modeling.md).
- **Change control** — a change that was pre-determined at the initial assessment and
  documented is not a "substantial modification" (Article 43(4)); anything else can trigger
  a new assessment. This is the EU analogue of an FDA
  [PCCP](./05-fda-samd.md), and the reason to write the change plan before certification.

Two duties fall on hospitals, insurers and integrators rather than on the original vendor:

- **Becoming the provider (Article 25)** — a deployer, distributor, importer or other third
  party that puts its name or trademark on a high-risk system, substantially modifies it, or
  changes a system's intended purpose so that it becomes high-risk takes on the provider's
  obligations. Settle this before rebranding, fine-tuning or repurposing a vendor's model.
- **Fundamental-rights impact assessment (Article 27)** — before first use of an Annex III
  system, it is required of bodies governed by public law, of private entities providing
  public services, and of any deployer using AI for creditworthiness or for life and health
  insurance risk assessment and pricing (Annex III point 2 systems are excluded).

**Incident reporting is *not* a new, faster clock.** This is a common misreading. The two
regimes use almost the same deadlines:

| Trigger | MDR Article 87 | AI Act Article 73 |
| --- | --- | --- |
| Serious incident, general rule | 15 days from awareness | 15 days from awareness |
| Death | 10 days (also unanticipated serious deterioration in health) | 10 days |
| Widest-impact case | 2 days — serious public health threat | 2 days — widespread infringement or critical-infrastructure disruption |

For AI that is an MDR/IVDR device, Article 73(10) goes further: the AI Act notification is
**limited to one category** — incidents that infringe obligations under Union law intended
to protect fundamental rights (Article 3(49)(c)). Deaths and health harms continue to go
through MDR vigilance. So the design is **one vigilance process with one extra triage
question**: "did this incident breach a fundamental-rights obligation — for example
unlawful discrimination in who was flagged?" If yes, a second notification goes to the
authority the Member State has designated. Fairness monitoring by subgroup
(see [AI risk & mitigation](./08-ai-risk-mitigation.md)) is what makes that question
answerable.

**Failure modes seen in practice:** classifying late and discovering a notified body is
needed; treating a vendor's GPAI model compliance as covering your high-risk *system*
(it does not — you are the provider of the system); logging that cannot reconstruct which
model version produced an output; and a human-oversight "control" that is only a
disclaimer.

## The rest of the world: no second AI Act

| Jurisdiction | Instrument | Position as of December 2026 |
| --- | --- | --- |
| **EU** | AI Act + MDR/IVDR | Horizontal law; high-risk dates 2 Dec 2027 and 2 Aug 2028 |
| **UK** | Medical-device regulation by MHRA; no AI statute | Government accepted all 44 recommendations of the National Commission into the Regulation of AI in Healthcare on 6 Oct 2026; MHRA published draft guidance on predetermined change control plans for software and AI devices on 11 Dec 2026 (consultation closes 12 Feb 2027), with consultation on qualifying and classifying AI devices in 2027, roadmap by spring 2027. The AI Airlock sandbox (phase 3) tests post-market monitoring |
| **Canada** | Health Canada pre-market guidance for machine-learning-enabled medical devices (Class II–IV) | Accepts a predetermined change control plan (change description, change protocol, impact assessment) and recommends a model-card-style summary in labelling. The horizontal AI bill (AIDA, in Bill C-27) died when Parliament was prorogued in 2025 |
| **US federal** | FDA device law; ONC certification | FDA reissued its Clinical Decision Support guidance in January 2026. ONC's **HTI-5** final rule (published 28 Oct 2026, effective 28 Dec 2026) **removes** the HTI-1 "source attribute" model-card and intervention-risk-management requirements from the decision-support criterion, keeping the requirement that users can select evidence-based and predictive interventions |
| **US states** | Colorado SB 26-189 | Signed 14 May 2026, it repealed and re-enacted the 2024 Colorado AI Act in narrower form: automated decision-making technology that materially influences "consequential decisions", which include health-care services. Developer documentation and deployer notice duties start 1 Jan 2027; adverse decisions need a plain-language explanation within 30 days and a route to human review. xAI dropped its challenge on 18 Dec 2026 and the Justice Department dropped its case, without prejudice, on 23 Dec 2026 |

Colorado is not the only state law an architect meets. Examples already in force, not a
complete survey:

| State law | What it requires |
| --- | --- |
| **Texas** HB 149 (TRAIGA), from 1 Jan 2026 | A provider of health care services or treatment tells the recipient that an AI system is used, no later than the first service (as soon as reasonably possible in an emergency) |
| **California** AB 3030, from 1 Jan 2025 | Generative-AI patient communications about clinical information carry a disclaimer and a way to reach a human, unless a licensed provider reviewed them first |
| **California** SB 1120, from 1 Jan 2025 | In health-plan and disability-insurer utilisation review, medical-necessity decisions stay with a licensed clinician, not an algorithm |
| **California** AB 489, from 1 Jan 2026 | AI may not use titles or wording that imply it is a licensed health professional |

**Federal pre-emption is contested, not settled.** Executive Order 14365 (11 December 2025)
directs the Justice Department to challenge state AI laws through a task force and calls for a
federal framework that would pre-empt them. An executive order does not itself repeal state law,
so build to the state duties in force and re-check before launch.

Two consequences. First, **US transparency is no longer a certification deliverable**: after
HTI-5, nothing in ONC certification forces an EHR vendor to hand a health system the
intended use, training data and subgroup performance of a predictive model. ONC's response
to comments says risk management for supplied predictive interventions may still be
considered best practice, and encourages users to discuss model quality and performance
with their developer before deployment — so the buyer must now demand that information
contractually (see [regulated AI artifacts](./07-regulated-ai-artifacts.md)). Second, **the EU and Canada pull
the other way**, requiring or recommending exactly that documentation. A product sold in
several markets should build to the strictest documentation set and switch off nothing.

## Lab

No hosted lab — this is a paper exercise that takes about an hour.

1. Pick three AI features from a product you know (or use: a radiology triage model, a
   prior-authorisation recommender for an insurer, and a discharge-summary drafting tool).
2. For each, write a one-sentence intended purpose, then fill one row of the classification
   table above: MDR device and class, Annex III point, result, date.
3. For the high-risk rows, list which evidence you already have for Articles 10, 12, 14 and
   15 and which is missing.
4. Write the incident-triage rule for one feature: which events go to MDR vigilance, which
   additionally trigger an AI Act notification, and who decides within what time.

You are done when a colleague can read the table and predict your compliance date without
asking you a question.

## Design guidance

1. **Classify from intended purpose, in writing, early.** Device class decides Article 6(1);
   Annex III decides Article 6(2). Record the reasoning even when the answer is "not
   high-risk" — Article 6(3) requires it for Annex III systems.
2. **Build to 2 Aug 2028, but do not wait for it.** Data-governance evidence and lifetime
   logging cannot be retrofitted onto a model trained without them.
3. **One governance system, several outputs.** Capture lineage, evaluation and monitoring
   once ([MLOps & model governance](./04-mlops-governance.md)) and render it as an AI Act
   technical file, an FDA submission section, a Health Canada labelling summary and a
   customer-facing model card.
4. **Extend vigilance rather than duplicating it.** Add the fundamental-rights triage
   question to the MDR process; do not create a parallel incident desk.
5. **Design human oversight as a function** — override, stop, and escalation paths with
   named roles — not as wording on a screen.
6. **Treat every date here as live.** Re-verify the timeline, the MDR/IVDR revision and
   state law before a launch decision.

## Check yourself

1. What are the two conditions of Article 6(1), and why does a class I self-declared software device not meet them?
2. Name two healthcare-related Annex III use cases that are high-risk without being medical devices.
3. After the Digital Omnibus, from which dates do high-risk obligations apply to Annex III systems and to MDR/IVDR devices?
4. Is the AI Act's serious-incident deadline faster than MDR vigilance? What extra notification does Article 73(10) leave for an AI medical device?
5. What did HTI-5 remove from US certification, and what does that change for a health system buying a predictive model?
6. Which Colorado duties start on 1 January 2027, and for what kind of decisions?

## Further reading

- [EU AI Act — consolidated text, article by article](https://artificialintelligenceact.eu/) · [Article 6](https://artificialintelligenceact.eu/article/6/) · [Article 73](https://artificialintelligenceact.eu/article/73/) · [Article 113 dates](https://artificialintelligenceact.eu/article/113/) · [Annex III](https://artificialintelligenceact.eu/annex/3/)
- [Regulation (EU) 2026/1744 — Digital Omnibus on AI (Official Journal)](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng) and a [practitioner summary of the changes](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
- [MDR Article 87 — reporting of serious incidents](https://www.legislation.gov.uk/eur/2017/745/article/87/adopted) · [MDR Annex VIII, Rule 11](https://www.legislation.gov.uk/eur/2017/745/annex/VIII/adopted)
- [MDCG 2025-6 — FAQ on the interplay between MDR/IVDR and the AI Act](https://health.ec.europa.eu/latest-updates/mdcg-2025-6-faq-interplay-between-medical-devices-regulation-vitro-diagnostic-medical-devices-2025-06-19_en)
- [HTI-5 final rule (Federal Register, 28 Oct 2026)](https://www.federalregister.gov/documents/2026/10/28/2026-21943/health-data-technology-and-interoperability-onc-deregulatory-actions-to-unleash-prosperity) · [FDA Clinical Decision Support Software guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software)
- [UK government response to the National Commission into the Regulation of AI in Healthcare](https://www.gov.uk/government/news/government-backs-recommendations-of-nhs-doctors-led-ai-commission) · [MHRA AI Airlock](https://www.gov.uk/government/collections/ai-airlock-the-regulatory-sandbox-for-aiamd)
- [Health Canada — pre-market guidance for machine learning-enabled medical devices](https://www.canada.ca/en/health-canada/services/drugs-health-products/medical-devices/application-information/guidance-documents/pre-market-guidance-machine-learning-enabled-medical-devices.html)
- [Colorado SB 26-189 — Automated Decision-Making Technology](https://leg.colorado.gov/bills/sb26-189)
- [MHRA — draft guidance on Predetermined Change Control Plans (consultation)](https://www.gov.uk/government/consultations/draft-guidance-on-predetermined-change-control-plans-pccps)
- [Texas HB 149 (TRAIGA), enrolled text](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm) · [Executive Order 14365](https://www.federalregister.gov/documents/2025/12/16/2025-23092/ensuring-a-national-policy-framework-for-artificial-intelligence)
- [AI Act Article 25](https://artificialintelligenceact.eu/article/25/) · [Article 27](https://artificialintelligenceact.eu/article/27/)
- [FDA SaMD & GMLP](./05-fda-samd.md) · [Regulated AI artifacts](./07-regulated-ai-artifacts.md) · [AI security: threat-modeling clinical AI](./11-ai-security-threat-modeling.md)
