# Canadian HLS architecture

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why a "Canadian" HLS integration is really up to 13 provincial and territorial integrations.
- Name the pan-Canadian standards layers (CACDI, CA Core+, CA Baseline, PS-CA) and who publishes each.
- State the status of federal interoperability legislation (Bill S-5) and of the main provincial health-privacy statutes, as of December 2026.
- Scope a multi-province platform with a province profile, budgeting for different privacy law and different standards vintages.

## Canada is a federation, not a single integration target

[FHIR profiles & regulation: US & Canada](./06-fhir-profiles-us-ca.md) gives the headline
difference. The US drives FHIR adoption through federal certification and payment rules. In
Canada, health care delivery is a provincial responsibility, so **each province and territory
runs its own clinical infrastructure under its own privacy law**, and pan-Canadian bodies
coordinate. "Supports Canada" is a portfolio of up to 13 targets.

```mermaid
flowchart TB
  FED["Pan-Canadian layer<br/>Infoway, CIHI, Health Canada"] -.->|"coordinates and funds"| PROV
  subgraph PROV["Provinces and territories own delivery and data"]
    AB["Alberta<br/>Netcare and Connect Care"]
    ON["Ontario<br/>provincial clinical viewers"]
    BC["British Columbia<br/>PharmaNet and Health Gateway"]
    QC["Quebec<br/>Quebec Health Record"]
    OT["Nine other jurisdictions"]
  end
```

## The pan-Canadian layer

Three organizations matter, and they do different jobs.

| Body | Role | What it publishes |
| --- | --- | --- |
| **Canada Health Infoway** | Federally funded not-for-profit; coordinates digital-health standards and programmes | FHIR exchange specifications: **CA Core+**, **PS-CA** (patient summary), **CA:FeX** (FHIR exchange), eReferral and eConsult specifications, and the Connected Care Trust Framework |
| **CIHI** (Canadian Institute for Health Information) | National health data steward | The **Pan-Canadian Health Data Content Framework** and its core subset, **CACDI** |
| **Health Canada** | Federal department | Policy and legislation, including Bill S-5 |

The standards stack, from meaning to wire format:

- **Pan-Canadian Health Data Content Framework (PCHDCF)** — CIHI's national health data
  standard: data elements, value sets and a common data model.
- **CACDI (Canadian Core Data for Interoperability)** — the core subset of that framework, the
  minimum data for point-of-care collection and exchange. It is the closest Canadian analogue to
  USCDI. A draft of Version 3 was published in September 2026; the latest final version is
  Version 2 (March 2026).
- **CA Core+** — Infoway's national core set of FHIR R4 profiles, which CIHI describes as
  working in tandem with CACDI. On Infoway's publishing site it is still a draft (1.2.0-DFT as
  of December 2026).
- **CA Baseline** — the older HL7 Canada profile set documenting common Canadian constraints
  (package version 1.2.0). Current pan-Canadian profiling work centres on CA Core+.
- **PS-CA** — the pan-Canadian Patient Summary, based on the International Patient Summary, for
  unplanned and cross-jurisdiction care.

Every one of these has a version in ballot or review at any given time. Pin the version in
your design and re-check the publisher's page before each release.

### Is any of it enforced? Mostly not

Adoption of Infoway and CIHI standards is voluntary. Provinces adopt at their own pace, and
procurement is the main lever: a province can require CA Core+ or PS-CA conformance in a tender.

The exception to check first is Ontario. Under the
[Digital Health Information Exchange regulation](https://www.ontariohealth.ca/digital/standards/info-exchange)
(O. Reg. 329/04, sections 26 to 34, in force since 1 January 2021), Ontario Health sets
interoperability specifications that health information custodians and their vendors have to
meet. Since 1 January 2025, accredited community pharmacies and integrated community health
service centres must also contribute certain data to the provincial electronic health record
following those specifications. These are Ontario Health's specifications, so do not assume
that CA Core+ conformance satisfies them.

That may change. **Bill S-5, the Connected Care for Canadians Act**, would require health
information technology that vendors license, sell or supply as a service to be interoperable,
and would prohibit data blocking by vendors. The government introduced it in the Senate on
4 February 2026; the Senate passed it in May 2026; as of December 2026 it is before a House of
Commons committee and is **not law**. Three points for architects:

- It targets **vendors**, not provinces or providers.
- Health Canada says it would apply only in provinces and territories without substantially
  similar legislation, so the patchwork continues.
- Health Canada presents it as accelerating adoption of the common standards in the
  pan-Canadian Interoperability Roadmap, which is the stack described above.

A vendor selling into Canada should design for CA Core+ and PS-CA now and treat data-blocking
practices (export fees, closed interfaces) as a liability, as they already are in the US under
[information blocking](./16-uscdi-tefca-labs.md) rules.

## Provincial privacy law: no single "Canadian HIPAA"

[Regional compliance](../03-compliance/05-regional-compliance.md) introduces PIPEDA, the federal
private-sector law. Health information is mostly governed provincially:

| Jurisdiction | Main health-information statute | Note |
| --- | --- | --- |
| Ontario | Personal Health Information Protection Act (PHIPA) | Deemed substantially similar to PIPEDA |
| New Brunswick | Personal Health Information Privacy and Access Act | Deemed substantially similar |
| Nova Scotia | Personal Health Information Act | Deemed substantially similar |
| Newfoundland and Labrador | Personal Health Information Act | Deemed substantially similar |
| Alberta | Health Information Act (HIA) | Custodian-based; Alberta also has a substantially similar private-sector law |
| Saskatchewan | The Health Information Protection Act (HIPA) | The acronym collides with US HIPAA |
| Quebec | **Act respecting health and social services information** (chapter R-22.1), mostly in force since 1 July 2024 | Health-specific regime alongside Law 25, Quebec's general privacy reform |
| British Columbia | No single health-privacy act: public-sector and private-sector privacy laws plus health-specific legislation | Map by type of custodian |
| Territories | PIPEDA applies to organizations as federally regulated; territories also have their own health-information laws | Confirm per territory |

Where a provincial law is deemed substantially similar, it generally applies instead of PIPEDA
inside that province; PIPEDA still governs cross-border and interprovincial commercial flows.
Each statute has its own rules for consent, disclosure, research use and breach notification,
and each has its own commissioner. A consent model built for PHIPA does not transfer unchanged
to Alberta's HIA or Quebec's act. In Quebec, do not stop at Law 25: health and social services
information has had its own statute since 2024.

Two further layers apply across provinces. First Nations, Inuit and Métis data governance
(often expressed through the OCAP principles of ownership, control, access and possession) is
an explicit design input for any population-level use. And public-sector custodians often put
data-location terms in contracts even where the statute is silent.

## Provincial architecture patterns

Each province built central infrastructure on its own timeline, usually around shared
registries (client, provider), domain repositories (labs, drugs, imaging) and a viewer. That is
why vintages differ.

- **Alberta.** **Alberta Netcare** is the provincial electronic health record. Its portal is a
  viewer over demographics, event history, lab results, immunizations and transcribed reports.
  It predates FHIR, so expect HL7v2 and document-based feeds and confirm what FHIR access exists. Separately, **Connect Care**
  is the provincial clinical information system used by provincial health agencies. Integrating
  "with Alberta" may mean either.
- **Ontario.** eHealth Ontario was folded into **Ontario Health**; its website was
  decommissioned in November 2026. Ontario runs three clinical viewers (ConnectingOntario
  ClinicalViewer operated by Ontario Health, ClinicalConnect operated by Hamilton Health
  Sciences, and the electronic Child Health Network operated by SickKids) and is consolidating
  them into one provincial viewer.
- **British Columbia.** **PharmaNet**, launched in 1995, records every prescription dispensed
  in a community pharmacy. **Health Gateway** is the citizen-facing portal for lab results,
  medications, immunizations and health visits. It is the clearest example of a provincial
  consumer-access pattern.
- **Quebec.** The **Québec Health Record** is the provincial clinical repository, with the
  Québec Health Booklet as the citizen portal, operating under the health-information act above.

### Worked example: a province profile

Before estimating, fill in one profile per province in scope. Below are two provinces for a hypothetical
medication-reconciliation product; the right-hand entries are the questions to answer from
primary sources, not assumptions.

| Question | Alberta | Ontario |
| --- | --- | --- |
| Provincial asset to integrate with | Netcare (view) or Connect Care (write)? | Which viewer today, and what is the consolidation timeline? |
| Interface standards offered | HL7v2 feeds, documents, any FHIR API? | Provincial repositories' interface specs, FHIR where offered |
| Identity | Provincial health number and client registry rules | Health card number and provincial client registry |
| Privacy statute and regulator | HIA; provincial commissioner | PHIPA; provincial commissioner |
| Your legal role | Custodian, affiliate or service provider? | Health information custodian, agent or service provider? |
| Binding interoperability rules | Any that apply to this product? | Which Ontario Health specifications under O. Reg. 329/04 apply to your customer? |
| Onboarding | Provincial conformance and privacy assessment | Provincial conformance, privacy impact assessment |
| Pan-Canadian standards required by the buyer | CA Core+ or PS-CA in the tender? | Same |
| Data location and language terms | From contract | From contract |

**Failure modes.** Teams assume a FHIR endpoint and find an HL7v2 interface with a provincial
message profile. They size onboarding as an API key when it is a conformance programme measured
in months. They reuse a US consent model. They treat a health card number as a national
identifier, though it is issued per province and a person who moves gets a new one (see
[identity matching](./13-patient-provider-identity.md)). And they build to a draft pan-Canadian
profile without pinning the version.

**Trade-off.** A canonical internal model based on CA Core+ with per-province adapters costs
more up front and makes the third province cheap. A province-specific build is faster for one
customer and expensive to generalize. Choose by how many provinces are really in the plan.

## Lab

Self-contained research exercise.

1. Pick two provinces. Complete the profile table for each from the province's own
   documentation. Record the URL and date for every cell.
2. Open the current CA Core+ and PS-CA guides. Note the version and status of each, and list
   three CA Core+ profiles your product would need.
3. Find the current status of Bill S-5 on LEGISinfo and state what would change in your design
   if it received Royal Assent tomorrow.
4. For Quebec, identify which obligations come from the health and social services information
   act and which from Law 25.

## Design guidance

1. **Scope by province explicitly.** "Alberta and Ontario, with BC planned" is buildable.
   "Canada" is not.
2. **Build the internal model on CA Core+ and CACDI, and pin versions**; both are still moving.
3. **Map each province's privacy statute and your legal role under it** before designing
   consent and access.
4. **Expect HL7v2 and document feeds next to FHIR** in the same province.
5. **Treat Infoway and CIHI as standard setters, not regulators**, check Ontario's binding
   specifications, and watch Bill S-5 for the point where the position changes for vendors.
6. **Budget provincial onboarding as a project** with its own conformance and privacy steps.

## Check yourself

1. Why is "we support Canada" not a buildable requirement?
2. Which body publishes CACDI, which publishes CA Core+, and how do the two relate?
3. What would Bill S-5 require, of whom, and what is its status as of December 2026?
4. Which statute governs health information in Quebec's health and social services network, and
   since when?
5. Which four provincial health-information laws has the federal privacy commissioner listed as
   substantially similar to PIPEDA?
6. Name two different Alberta systems a vendor might mean by "integrating with Alberta".

## Further reading

- [Canada Health Infoway — interoperability](https://www.infoway-inforoute.ca/en/what-we-do/connected-care/interoperability) · [CA Core+](https://simplifier.net/guide/ca-core?version=current) · [CA:FeX](https://simplifier.net/guide/ca-fex?version=current) · [CA Baseline (HL7 Canada repository)](https://github.com/HL7-Canada/ca-baseline)
- [CIHI — connected care and the Pan-Canadian Health Data Content Framework](https://www.cihi.ca/en/connected-care) · [CACDI](https://connected-care.cihi.ca/en/products/v3/CACDI/)
- [Parliament of Canada — Bill S-5 on LEGISinfo](https://www.parl.ca/LegisInfo/en/bill/45-1/s-5) · [Health Canada — announcement of the Connected Care for Canadians Act](https://www.canada.ca/en/health-canada/news/2026/02/the-government-of-canada-introduces-legislation-to-build-a-more-connected-health-care-system.html)
- [Office of the Privacy Commissioner of Canada — provincial laws that may apply instead of PIPEDA](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/r_o_p/prov-pipeda/) · [Quebec — Act respecting health and social services information](https://www.legisquebec.gouv.qc.ca/en/document/cs/R-22.1) · [Alberta — Health Information Act](https://www.alberta.ca/health-information-act)
- [Alberta Netcare](https://www.albertanetcare.ca/) · [Ontario Health — clinical viewer consolidation](https://www.ontariohealth.ca/digital/innovations/clinical-viewer) · [BC PharmaNet](https://www2.gov.bc.ca/gov/content/health/health-drug-coverage/pharmacare-for-bc-residents/pharmanet) · [BC Health Gateway](https://www2.gov.bc.ca/gov/content/health/managing-your-health/health-gateway) · [Quebec — your health information](https://www.quebec.ca/en/health/your-health-information)
- [FHIR profiles & regulation: US & Canada](./06-fhir-profiles-us-ca.md) · [Regional compliance](../03-compliance/05-regional-compliance.md)
