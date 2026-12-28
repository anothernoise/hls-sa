# Health Information Exchange (HIE) architecture

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Distinguish centralized, federated and hybrid HIE models and say what each costs.
- Name the exchange patterns (query, push, notification) and the protocols behind each: IHE XCPD, XCA and XDS.b, Direct, HL7v2 ADT, and FHIR.
- Explain what a record locator service does and why patient matching decides whether query exchange works.
- Place regional HIEs, national frameworks (Carequality, CommonWell, eHealth Exchange) and TEFCA correctly, and choose a connection route.

## The N-to-N problem HIEs exist to solve

[EHR integration](./00-ehr-integration.md) covers point-to-point connections to an EHR you have
a direct relationship with. That does not scale to a region: 50 health systems connected
pairwise need 1,225 connections (50 × 49 / 2), each with its own agreement, interface and test
cycle. A **Health Information Exchange** acts as a hub: each participant connects once and
reaches the others through it.

```mermaid
flowchart TB
  subgraph P2P["Point-to-point: connections grow with the square of members"]
    A1["Org A"] --- B1["Org B"]
    A1 --- C1["Org C"]
    B1 --- C1
    A1 --- D1["Org D"]
    B1 --- D1
    C1 --- D1
  end
  subgraph Hub["HIE hub: one connection per member"]
    A2["Org A"] --> HIE["HIE"]
    B2["Org B"] --> HIE
    C2["Org C"] --> HIE
    D2["Org D"] --> HIE
  end
```

## Three architectural models

- **Centralized.** The HIE ingests and stores copies of participants' data in a central
  repository. Queries are fast, the data can be normalized once, and population-level analytics
  and public-health reporting are possible. The cost: participants must trust the HIE with a
  full copy, the copy can be stale, and a breach or outage affects everyone.
- **Federated.** Clinical data stays with each participant. The HIE holds at most an index of
  where a patient has records, and each query fans out to the sources in real time. There is no
  central copy to breach, but every query depends on every source being up and fast, and
  nothing can be analyzed across the population.
- **Hybrid.** A federated core plus some central data, typically a master patient index, a
  record locator, an encounter-notification feed and sometimes a cached summary.

Published descriptions disagree about which model is most common, and few operating HIEs are
pure examples of one. Treat them as design points. Ask an HIE four concrete questions instead:
what do you store, who is the custodian, how fresh is it, and what can I query across patients?

The national networks differ in the same way. **CommonWell** runs a central record locator and
patient index for its members. **Carequality** is a framework of rules and a directory, with
no central patient index: implementers query each other directly, using its directory to
decide whom to ask.

## Exchange patterns and the protocols behind them

| Pattern | What happens | Protocols a practitioner will meet |
| --- | --- | --- |
| **Query (pull)** | Find where a patient has records, then retrieve documents | IHE **XCPD** (cross-community patient discovery) and **XCA** (cross-gateway query and retrieve) between communities; IHE **XDS.b** (registry and repository) inside one community; payload usually a [C-CDA](../02-interoperability/09-cda-x12-claims.md) document |
| **Directed push** | Send a referral, discharge summary or result to a known recipient | **Direct** secure messaging (S/MIME over SMTP through accredited HISPs, trust anchored by DirectTrust); IHE XDR and XCDR |
| **Event notification** | Tell a care team their patient was admitted, discharged or transferred | [HL7v2](../02-interoperability/00-hl7v2.md) ADT feeds into the HIE, matched against subscriber panels |
| **FHIR API** | Query or retrieve discrete resources | [FHIR](../02-interoperability/01-fhir.md) R4 with US Core; IHE PDQm and MHD mirror the document pattern in FHIR; TEFCA "facilitated FHIR" |

Most cross-network exchange today is still document query over XCPD and XCA. FHIR is the
direction, not yet the bulk of the traffic.

## The record locator and the query flow

```mermaid
sequenceDiagram
  participant Clin as Clinician EHR
  participant GW as HIE gateway and record locator
  participant OrgB as Participant B
  participant OrgC as Participant C
  Clin->>GW: XCPD patient discovery with demographics
  GW->>GW: Match against index, pick candidate sources
  GW->>OrgB: XCPD query
  GW->>OrgC: XCPD query
  OrgB-->>GW: Match, local patient id
  OrgC-->>GW: No match
  GW->>OrgB: XCA find documents, then retrieve
  OrgB-->>GW: C-CDA documents
  GW-->>Clin: Consolidated document list
```

A **record locator service** stores no clinical data. It answers one question: which
participants probably hold records for this person? There is no national patient identifier
in the United States, so the answer comes from demographic matching (name, date of birth, sex,
address, phone), which is the
[patient-matching](../02-interoperability/13-patient-provider-identity.md) problem at its
hardest: unaffiliated organizations, different registration habits, no shared identifier.
Responders are deliberately conservative, because returning the wrong person's record is
worse than returning nothing. The consequence an architect must design for is that **"no
documents found" does not mean "no records exist"**.

## Worked example: an admission notification

Since the 2020 CMS Interoperability and Patient Access rule, the Medicare hospital Conditions
of Participation (42 CFR 482.24(d)) require a hospital whose system can produce HL7 2.5.1
messages to send electronic notifications at emergency-department registration, inpatient
admission, discharge and transfer. They go to the patient's established primary care
practitioner or practice group, to any other practitioner or group the patient identifies as
primarily responsible for their care, and to post-acute providers, directly or through an
intermediary such as an HIE. They must carry at least the patient's name, the treating practitioner's name and
the sending institution. Most hospitals meet this by sending their ADT feed to an HIE that
routes it. A minimal admission message:

```
MSH|^~\&|ADT|GENHOSP|HIE|STATEHIE|20261221083000||ADT^A01^ADT_A01|MSG00001|P|2.5.1
EVN|A01|20261221083000
PID|1||123456^^^GENHOSP^MR||DOE^JANE^Q||19650412|F
PV1|1|I|4W^412^A^GENHOSP||||1234567890^SMITH^JOHN^^^^^^NPI
```

MSH-4 is the sending institution, PID-5 the patient name, PV1-7 the attending practitioner:
the three required elements. The HIE's work is everything after receipt: match PID to its
index, look up which practices have this patient on a submitted panel, apply consent and
sensitive-data rules (a psychiatric or substance-use unit in PV1-3 can itself disclose a
diagnosis; see [behavioral health data](../03-compliance/07-behavioral-health-data.md)), then
deliver by Direct, by a portal work-list or as a FHIR notification. This is a subscription
pattern, not a query, and it is often the highest-value HIE service for the least integration
work.

## HIE, national frameworks and TEFCA

| Layer | Scope | Typical mechanism |
| --- | --- | --- |
| [EHR integration](./00-ehr-integration.md) | Point-to-point with known partners | HL7v2, FHIR API, SMART launch |
| Regional or state HIE | Unaffiliated organizations in one geography | ADT notifications, document query, sometimes a central repository |
| National frameworks | Networks and vendors nationwide | Carequality (framework), CommonWell (network), eHealth Exchange (network) |
| [TEFCA](../02-interoperability/16-uscdi-tefca-labs.md) | A federally recognized network of networks | Exchange between Qualified Health Information Networks (QHINs) under the Common Agreement |
| CMS Aligned Networks | Networks that voluntarily pledge to meet CMS's Interoperability Framework | FHIR APIs, patient-app access, encounter notifications by FHIR Subscription |

**TEFCA** is governed by a Common Agreement and a QHIN Technical Framework, operated by a
Recognized Coordinating Entity (The Sequoia Project) under ONC. An organization joins as a
Participant of a QHIN, or as a Subparticipant through a network or vendor already connected to
one. The technical framework defines three modalities: **QHIN Query** (built on XCPD and XCA),
**QHIN Message Delivery** (push), and **Facilitated FHIR**, in which QHINs help parties
discover each other's FHIR endpoints and establish trust, and the FHIR call then goes directly
between them. Six exchange purposes are defined: treatment, payment, health care operations,
public health, individual access services and government benefits determination. Which of
them oblige a response is set in the standard operating procedures and has changed more than
once, so check the current documents.

As of December 2026 the coordinating entity lists **11 designated QHINs**: CommonWell,
eClinicalWorks (PrismaNet), eHealth Exchange, Epic Nexus, Health Gorilla, Kno2, KONZA,
MedAllies, Netsmart, Oracle Health Information Network and Surescripts. HHS
[announced](https://www.hhs.gov/press-room/onc-strengthens-tefca-one-billion-health-records-exchanged.html)
more than 1 billion health records exchanged in June 2026, up from about 10 million before
2025. In December 2026 ONC
[reported](https://healthit.gov/blog/tefca/hospital-participation-in-the-trusted-exchange-framework-and-common-agreement-grows/)
nearly 25,000 connected organizations and more than 2 billion documents exchanged. The
Department of Veterans Affairs and the Department of War joined in November 2026. Epic reported in June 2025 that more than 1,000 hospitals and 22,000
clinics using its software were live through Epic Nexus.

Two corrections to common shorthand. **Carequality is not a QHIN.** It remains a separate
interoperability framework, still carries a large volume of document exchange, and has said
it will align its policies with TEFCA. **CommonWell and eHealth Exchange are both**: networks
in their own right and designated QHINs. A regional HIE reaches TEFCA by being a participant
of a QHIN, not by being one.

**CMS Aligned Networks** are the other route you will be asked about. They belong to the CMS
Health Tech Ecosystem, announced in July 2025. A network volunteers to meet the
[CMS Interoperability Framework](https://www.cms.gov/initiatives/health-technology-ecosystem/overview/interoperability-framework),
whose criteria include FHIR APIs on US Core and USCDI v3 or later, and, from 4 July 2026,
appointment and encounter notifications by FHIR Subscription where law permits. It is a pledge
against criteria, not a regulation or a replacement for TEFCA's Common Agreement. ONC
[wrote in December 2025](https://healthit.gov/blog/insights-updates/the-tide-and-the-speedboats-tefca-and-cms-aligned-networks/)
that every designated QHIN had also pledged. Ask a network which criteria work in production
today, not only which it has pledged.

## Governance: the trust framework behind the technology

An HIE is a legal construct as much as a technical one. Participants sign a common agreement
covering permitted purposes, breach duties and liability; eHealth Exchange's is the Data Use
and Reciprocal Support Agreement (DURSA), and TEFCA's is the Common Agreement with flow-down
terms. **Consent models vary by state**: some exchange by default unless the patient opts out,
others require opt-in, and substance-use, mental-health, HIV and reproductive-health data
often carry stricter rules. See
[consent management architecture](../03-compliance/09-consent-management-architecture.md) for
enforcing this in software. Purpose of use is asserted by the requester and largely trusted, so
audit of who asked, for whom and why is the main control against misuse.

**The HIE is itself a regulated actor.** Under the
[information blocking](https://healthit.gov/information-blocking/) rules (45 CFR Part 171),
health information exchanges and networks are covered alongside providers and certified health
IT developers, and the HHS Office of Inspector General can fine an exchange or network up to
$1 million per violation (42 CFR Part 1003). Design any filtering, delay or withholding,
including the sensitive-data rules above, so that it is required by law or meets a regulatory
exception, and record which. An HIE that handles PHI for covered entities is also generally
their [HIPAA](../03-compliance/00-hipaa.md) business associate, so its business associate
agreements limit what it may do with the data it holds. See
[USCDI, information blocking & TEFCA](../02-interoperability/16-uscdi-tefca-labs.md).

## What breaks

- **False negatives look like empty charts.** Show "no records found at the sources queried",
  list the sources, and offer a retry with corrected demographics.
- **Fan-out latency.** A federated query is as slow as its slowest responder. Query in the
  background at registration or scheduling, not when the clinician opens the chart, and set
  per-responder timeouts.
- **Document overload.** One patient can return many near-identical C-CDA documents. Without
  de-duplication and reconciliation of problems, medications and allergies, clinicians stop
  looking.
- **Central repositories concentrate risk.** A centralized HIE is a single breach and a single
  outage for a whole region; ask for its recovery objectives and incident history.
- **Notification noise.** ADT alerts for every registration event repeat the
  [alert-fatigue](./04-realtime-streaming-analytics.md) problem; filter by panel and event type.

## Lab

No lab repository covers HIE exchange. A self-contained exercise:

1. Take the ADT message above and write the routing rule in pseudocode: inputs are the
   message, a panel table (practice, patient identifiers) and a consent table. Decide what
   happens when the patient matches two panel entries with different demographics.
2. For a 30-hospital region, compare the number of connections for point-to-point and hub
   designs, then list which of the four exchange patterns each design can support.

## Design guidance

1. **Pick the pattern before the network.** Point-of-care lookup is a query; care-team
   awareness is a notification; a referral is a push. They are different integrations.
2. **Connect through your EHR's network first.** Most certified EHRs already offer a route to a
   national framework or QHIN. Building your own gateway is justified only when you are not on
   such an EHR.
3. **Name the route to TEFCA explicitly.** Which QHIN, as participant or subparticipant, for
   which exchange purposes. "We are on Carequality" no longer answers the question.
4. **Keep the regional HIE for what national networks do not do well**: ADT notifications,
   public-health reporting, Medicaid programmes and community organizations.
5. **Design for missing data.** Treat every query result as possibly incomplete and say so in
   the user interface.
6. **Check the consent model per state** before assuming exchange is on or off by default.

## Check yourself

1. What does a record locator service store, and why does "no documents found" not mean the patient has no records?
2. Which IHE profiles carry patient discovery and document retrieval between networks, and which is used inside a single community?
3. What must a hospital's admission notification contain under 42 CFR 482.24(d), and to whom is it sent?
4. Is Carequality a QHIN? How does a regional HIE take part in TEFCA?
5. What are the three exchange modalities in the QHIN Technical Framework?

## Further reading

- RCE [designated QHINs](https://rce.sequoiaproject.org/designated-qhins/) · [Common Agreement, QHIN Technical Framework and SOPs](https://rce.sequoiaproject.org/tefca-and-rce-resources/)
- ONC [history and growth of TEFCA](https://healthit.gov/resources/data-liquidity-affordability-and-access-the-history-growth-of-tefca/) · [HIE basics](https://healthit.gov/health-it-basics/hie/)
- IHE IT Infrastructure: [XDS.b](https://profiles.ihe.net/ITI/TF/Volume1/ch-10.html) · [XCA](https://profiles.ihe.net/ITI/TF/Volume1/ch-18.html) · [XCPD](https://profiles.ihe.net/ITI/TF/Volume1/ch-27.html) · [MHD](https://profiles.ihe.net/ITI/MHD/)
- [42 CFR 482.24](https://www.ecfr.gov/current/title-42/section-482.24) — electronic patient event notifications
- [Carequality](https://carequality.org/) · [CommonWell Health Alliance](https://www.commonwellalliance.org/) · [eHealth Exchange DURSA](https://ehealthexchange.org/dursa/)
- Epic, [over 1,000 hospitals connect to TEFCA with Epic Nexus](https://www.epic.com/epic/post/over-1000-hospitals-connect-to-tefca-with-epic-nexus/) (June 2025)
- [USCDI, information blocking & TEFCA](../02-interoperability/16-uscdi-tefca-labs.md)
