# On-premises & hybrid for HLS

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain why much of HLS still runs on-premises, and will for years.
- Design a hybrid architecture that keeps the system of record on-premises and extends to cloud.
- Size the network link and the store-and-forward buffer that a hybrid feed depends on.
- Choose connectivity and distributed-cloud options for a regulated workload, including what each does when the link to the cloud is down.

## Cloud is not the whole story

The previous chapters are cloud-first, but the operational reality of health and life science is **hybrid**: mission-critical systems run on-premises while new capabilities (FHIR APIs, analytics, AI) extend into the cloud. An SA who assumes everything goes to the cloud will design something the hospital cannot run and the CISO will not approve.

### Why HLS still runs on-premises

- **Legacy systems of record.** EHRs (Epic, Oracle Health, MEDITECH) and PACS are often on-premises or in vendor-hosted data centres. Epic can also be hosted on public cloud; both Microsoft and AWS publish offerings for it. Many organisations still run their EHR in their own or the vendor's facilities.
- **Disconnected operation.** A hospital must keep treating patients if its internet link drops. Clinical systems frequently need to operate without a cloud control plane.
- **Proximity to devices.** Imaging modalities, infusion pumps, monitors and lab instruments are physically in the building; they need local connectivity that does not depend on a WAN link.
- **Data sovereignty and residency.** Law or policy may require that patient data stays in the building, the country or a sovereign boundary. See [GDPR and data residency](../03-compliance/03-gdpr-residency.md) and [Canadian HLS architecture](../02-interoperability/17-canadian-hls-architecture.md).
- **Sunk cost and existing HPC.** On-premises genomics clusters and storage represent real investment; re-platforming is gradual.
- **Regulatory caution.** Validated GxP and clinical systems are not rebuilt lightly. See [GxP and 21 CFR Part 11](../03-compliance/02-gxp-part11.md).

## On-premises building blocks

| Capability | On-premises building block | Notes (as of December 2026) |
| --- | --- | --- |
| Compute and virtualisation | VMware vSphere, Nutanix, Red Hat OpenShift or other Kubernetes | |
| Object and file storage | S3-compatible object stores and enterprise NAS/SAN arrays | Check S3 API compatibility for the features your tools use (multipart upload, object lock, versioning). |
| Clinical interface engine | Rhapsody, Infor Cloverleaf, Mirth Connect, Open Integration Engine (MLLP termination, see [HL7v2](../02-interoperability/00-hl7v2.md)) | **Mirth Connect is commercial-licence only from version 4.6.** NextGen announced the change on 19 March 2025; the last open-source release is 4.5.2. Open Integration Engine is the community fork (MPL-2.0). |
| Imaging | PACS and vendor-neutral archive (VNA) | See [DICOM and imaging](../02-interoperability/02-dicom-imaging.md). |
| Genomics compute | HPC clusters with Slurm or similar schedulers | See [Sequencing pipelines](../07-genomics/00-sequencing-pipelines.md). |
| Identity | Active Directory or LDAP, usually federated to a cloud identity provider | |

The Mirth licensing change matters for sizing and cost. A design that says "Mirth, because it is free" is out of date: either budget for a commercial licence, stay on 4.5.2 and accept that it receives no further open-source releases, or evaluate Open Integration Engine and its support model. Whichever you choose, record it as a decision; interface engines are long-lived and carry PHI.

## Hybrid patterns

The dominant pattern: keep the system of record where it must live and use the cloud for elastic analytics, AI and disaster recovery.

```mermaid
flowchart TB
  subgraph OnPrem["On-premises (system of record)"]
    EHR["EHR"]
    PACS["PACS / VNA"]
    Engine["Interface engine<br/>(store and forward)"]
    HPC["Genomics HPC (Slurm)"]
  end
  subgraph Cloud["Cloud (elastic analytics and AI)"]
    Lake["Lakehouse or warehouse"]
    AI["ML and GenAI"]
    DR["DR and archive storage"]
  end
  EHR --> Engine
  Engine -->|"governed feed over private link"| Lake
  PACS -->|"archive tier"| DR
  HPC -->|"burst at peak"| Lake
  Lake --> AI
```

Common designs:

- **Cloud as the analytics and AI layer.** The interface engine sends a governed feed to a cloud lakehouse ([OMOP](../02-interoperability/04-omop-cdm.md), RWD) while the EHR stays where it is. See [EHR integration](../08-integration/00-ehr-integration.md).
- **Cloud bursting.** Genomics or imaging-AI batch workloads run on-premises normally and burst to cloud for peaks. This only pays off if the input data is already in the cloud or small enough to move in time (see the sizing below).
- **DR and archive to cloud.** Cold imaging archives and backups tier to cloud object storage.
- **Edge inference.** Models run near the device (for example imaging triage); training and aggregation happen centrally. See [NVIDIA for HLS](./07-nvidia.md).

## Worked example: sizing the link and the buffer

A 600-bed hospital wants to (a) seed a cloud archive with 50 TB of historical imaging, (b) send about 40 GB of new studies per day, and (c) stream an HL7v2 feed to a cloud lakehouse. The volumes are illustrative; the arithmetic is the point.

**Seeding 50 TB.** Transfer time = data in bits ÷ usable link rate.

| Link | Usable at 70% | Time for 50 TB (4 × 10^14 bits) |
| --- | --- | --- |
| 1 Gbps | 0.7 Gbps | about 571,000 s, or 6.6 days |
| 10 Gbps | 7 Gbps | about 57,000 s, or 16 hours |

At 1 Gbps the seed occupies most of the link for a week, on a circuit that also carries production traffic. Options: schedule it out of hours with rate limiting, rent a larger circuit temporarily, or ship the data on a physical transfer appliance. Decide before the project plan assumes a date.

**Daily 40 GB.** 3.2 × 10^11 bits ÷ 0.7 Gbps is about 460 s, under eight minutes on the 1 Gbps link. Steady state is not the constraint; the seed is.

**HL7v2 feed during a link outage.** Assume 40 messages per second at 2 KB each. During a four-hour outage the interface engine must queue 40 × 3,600 × 4 = 576,000 messages, about 1.2 GB. That is trivial for disk and significant for operations: someone must know the queue is growing, the engine must preserve order per patient when it drains, and downstream consumers must tolerate a burst of four hours of events arriving in minutes. Write the outage behaviour into the design:

1. The engine acknowledges the EHR as soon as the message is persisted locally, not when the cloud accepts it. Otherwise a WAN fault backs up into the EHR's outbound queue.
2. The cloud endpoint is idempotent, so replays after a partial failure do not duplicate. Key on the sending application and facility (`MSH-3`, `MSH-4`) together with the message control ID (`MSH-10`): the control ID alone is unique only within a sender, and some senders reset or reuse it. Quarantine a message whose key has been seen but whose content differs; do not discard it.
3. Queue depth and oldest-message age are alarmed, with a stated maximum outage the buffer is sized for.
4. Clinical workflows that must work during the outage do not depend on the cloud at all.

See [Event-driven integration](../08-integration/01-event-driven.md) for the delivery-guarantee patterns.

## Recovery and ransomware

Copying backups to cloud storage is not a recovery plan. The HIPAA Security Rule's contingency standard (45 CFR 164.308(a)(7)) requires a data backup plan, a disaster recovery plan and an emergency mode operation plan; see [HIPAA](../03-compliance/00-hipaa.md). Design for an attacker who holds administrator credentials:

- **Set RPO and RTO per system** with clinical owners. The EHR, PACS and the interface engine rarely share one target.
- **Keep one backup copy immutable and isolated:** object lock or offline media, in a separate account with separate credentials, so that whoever can encrypt production cannot also delete the backup.
- **Test restores on a schedule**, including identity services and the interface engine's configuration, and time them against the RTO.
- **Write the order of restoration and the downtime procedures** before the incident, and check restored systems for the intruder before reconnecting them.

## Connectivity

Hybrid stands or falls on the network. For PHI-bearing traffic:

- **Dedicated circuits**: AWS Direct Connect, Azure ExpressRoute, Google Cloud Interconnect. They give predictable latency and bandwidth. They are private but not encrypted: AWS and Microsoft both document that traffic on Direct Connect and ExpressRoute is not encrypted by default. Keep TLS on the application traffic and add MACsec or IPsec where your policy requires link encryption.
- **Two paths.** A single circuit is a single point of failure. Use two circuits on diverse paths, or a circuit with a site-to-site VPN as backup, and test the failover.
- **Private endpoints** so cloud-managed services are reachable without crossing the public internet.
- **Egress cost.** Pulling imaging and genomics data back out is billed. Model it in the [TCO](../01-foundations/03-tradeoffs-tco.md).

## Distributed cloud and sovereign options

When you need the cloud operating model but the data must stay on-premises or in-country, the hyperscalers offer hardware or regions under their control plane. They differ most in what happens when the link to the public cloud is lost.

| Provider | Offering | Behaviour without a link to the public cloud |
| --- | --- | --- |
| AWS | **Outposts** (AWS-operated racks in your data centre) | Depends on a service link to its parent Region. During a disconnect, running instances continue to run, but plan for the loss of Region-dependent operations. |
| AWS | **AWS European Sovereign Cloud** | A separate cloud located entirely in the EU; its first Region is in Brandenburg, Germany. It is a jurisdictional option, not an on-premises one. |
| Microsoft | **Azure Local** (formerly Azure Stack HCI) | Supports deployments that are connected to or disconnected from the cloud. |
| Microsoft | **Azure Stack Hub** | A separate product, still current, that delivers Azure services from an on-premises appliance and can be deployed disconnected. It was not renamed to Azure Local. |
| Google | **Google Distributed Cloud** (connected and air-gapped) | The air-gapped variant does not require connectivity to Google Cloud. |

Reach for these when residency, proximity or disconnected operation rule out a public Region and you still want managed-service consistency. Expect a smaller service catalogue than a public Region; in particular, do not assume the managed health services from the earlier chapters (managed FHIR, imaging and genomics services) are available on them. Verify service by service.

## Compliance shifts on-premises

The [HIPAA](../03-compliance/00-hipaa.md) shared-responsibility line moves when you run on-premises: there is no cloud provider handling the physical and infrastructure layers, so you own physical security, hardware lifecycle, patching, network segmentation and the full audit chain. A hybrid design must reconcile two control regimes (your on-premises controls and the cloud's shared-responsibility model) into one posture you can evidence for [HITRUST](../03-compliance/01-hitrust.md) or GxP. In practice that means one identity source, one log pipeline that receives both on-premises and cloud audit events, and one inventory of where PHI lives.

## Failure modes and trade-offs

- **The cloud becomes a hidden dependency of a clinical workflow.** A sign-on, a terminology lookup or a decision-support call that reaches the cloud will fail in an outage. Trace each clinical path and confirm it completes locally.
- **Two copies drift.** Once data is replicated to the cloud, corrections and deletions made at source must propagate. Design the correction path (HL7v2 merges and updates, FHIR resource versions) on day one.
- **Burst that cannot start.** A burst job whose input must first cross a 1 Gbps link does not finish sooner than the on-premises queue. Burst works for compute-heavy, data-light steps or when data is already replicated.
- **Operating two platforms with one team.** Hybrid doubles the skills needed (virtualisation and storage, plus cloud). Staff for both or narrow one side.
- **Licence changes in long-lived components.** The Mirth change is the recent example. Check the licence and support status of every on-premises component at each renewal.
- **Appliance lifecycle.** Distributed-cloud hardware has its own refresh and capacity lead times. Capacity planning is back.

## A decision guide

| Lean on-premises when… | Lean cloud when… | Lean hybrid when… |
| --- | --- | --- |
| Data cannot leave the building or country | Demand is elastic or variable | You have an on-premises system of record and want cloud analytics or AI |
| Disconnected operation is required | Greenfield, no legacy estate | DR or archive goes to cloud while production stays local |
| There is a large existing validated or HPC investment | You want managed clinical services (FHIR, imaging, genomics) | Peak genomics or imaging workloads can burst |

Most real HLS architectures are hybrid. The SA's job is to place each component where its constraints are best satisfied and to design governed, well-connected boundaries between them.

## Lab

A desk exercise; no equipment needed.

1. Take a hospital you know (or invent one) and list its five most important clinical systems. For each, write where it runs and whether it must work with the WAN down.
2. Pick one outbound feed (for example ADT to a cloud lakehouse). Estimate messages per second and message size, choose a maximum outage to survive, and compute the queue size as in the worked example.
3. Choose a historical dataset to seed (imaging or genomics) and compute the transfer time on the link the site actually has, at 70% utilisation.
4. Draw the data flow and mark, for each arrow, what happens when the link is down and who is alerted.

Success criterion: every arrow that crosses the site boundary has a stated outage behaviour and an owner, and your seed plan has a duration you calculated instead of assumed.

## Design guidance

- Start from the list of workflows that must survive a WAN outage and keep every dependency of those workflows local.
- Acknowledge at the edge, persist, then forward; make cloud ingestion idempotent.
- Size the link for the seed and the failover path, not only for steady state.
- Use two diverse network paths for any feed the business depends on, and test failover on a schedule.
- Treat distributed-cloud appliances as a reduced catalogue and verify each service you need.
- Re-check licence and support terms for on-premises components (interface engines especially) at each renewal.

## Check yourself

1. A hospital insists its EHR must keep functioning during an internet outage. What does this rule out, and which hybrid pattern fits?
2. What changed in Mirth Connect licensing with version 4.6, and what are the three options for a site that was running the open-source edition?
3. Using the worked example's method, roughly how long does it take to move 50 TB over a 1 Gbps link at 70% utilisation?
4. Why should the interface engine acknowledge the EHR once a message is persisted locally, not once the cloud has accepted it?
5. Which Microsoft product was renamed Azure Local, and which similarly named product was not?
6. How does the HIPAA shared-responsibility boundary differ between a managed cloud service and an on-premises deployment?

## Further reading

- [A New Era for Mirth Connect (NextGen Healthcare, March 2025)](https://www.nextgen.com/blog/industry-news/a-new-era-for-mirth-connect-by-nextgen-healthcare) and [Open Integration Engine (GitHub)](https://github.com/OpenIntegrationEngine/engine)
- [AWS Outposts connectivity to AWS Regions](https://docs.aws.amazon.com/outposts/latest/network-userguide/region-connectivity.html) and [Outposts failure modes](https://docs.aws.amazon.com/whitepapers/latest/aws-outposts-high-availability-design/thinking-in-terms-of-failure-modes.html)
- [AWS European Sovereign Cloud](https://aws.eu/)
- [Azure Local documentation](https://learn.microsoft.com/en-us/azure/azure-local/) and [Azure Stack Hub overview](https://learn.microsoft.com/en-us/azure-stack/operator/azure-stack-overview)
- [Google Distributed Cloud documentation](https://docs.cloud.google.com/distributed-cloud/docs)
- [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html) ([encryption](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html)), [Azure ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction) ([encryption](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-encryption)) and [Google Cloud Interconnect](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/overview)
- [Epic on AWS](https://aws.amazon.com/health/solutions/epic/) and [Epic on Azure](https://www.microsoft.com/en-us/health-solutions/epic-on-azure)
