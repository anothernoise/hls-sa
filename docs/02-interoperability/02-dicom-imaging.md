# DICOM & medical imaging

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Explain the DICOM information model and how patients, studies, series and instances relate.
- Choose between DIMSE networking and DICOMweb, and read a QIDO-RS query and its response.
- Describe how AI results (segmentations, measurements) and FHIR `ImagingStudy` connect imaging to the rest of the record.
- Apply the DICOM de-identification profile and its options, and say what it does not cover.
- Design a cloud imaging architecture around the cost drivers: pixels, tiers and egress.

## What DICOM is

DICOM (Digital Imaging and Communications in Medicine) is the standard for representing, storing and transmitting medical images and their metadata, from the scanner to the radiologist's workstation. A DICOM object is not just pixels: it is pixels plus a large set of tagged attributes (patient, study, equipment, acquisition parameters) in one file.

Imaging is among the highest-volume data types in health care. A single CT or MR study holds hundreds or thousands of images, and a hospital archive (PACS, Picture Archiving and Communication System) grows for decades because retention rules are long. Storage tiering and data movement are therefore first-order architecture decisions.

## The DICOM information model

```mermaid
flowchart TB
  Patient["Patient<br/>(Patient ID, name, birth date)"] --> Study
  Study["Study<br/>one imaging exam<br/>(Study Instance UID)"] --> Series
  Series["Series<br/>one acquisition or reconstruction<br/>(Series Instance UID)"] --> Instance
  Instance["Instance<br/>one image or other object<br/>(SOP Instance UID)"]
```

Each level has a globally unique identifier (UID), and integrations query and retrieve by those UIDs. Attributes are addressed by a tag, a pair of four-digit hexadecimal numbers:

| Tag | Attribute | Why you care |
| --- | --- | --- |
| (0010,0020) | Patient ID | The MRN as the imaging system knows it; often differs from the EHR's |
| (0008,0050) | Accession Number | Links the study to the order in the radiology information system |
| (0020,000D) | Study Instance UID | The key for a study |
| (0020,000E) | Series Instance UID | The key for a series |
| (0008,0018) | SOP Instance UID | The key for one object |
| (0008,0060) | Modality | CT, MR, US, DX and so on |
| (0028,0301) | Burned In Annotation | Whether text is baked into the pixels |

An instance is not always an image. Its **SOP Class** says what it is: a CT image, a structured report, a segmentation, a presentation state. Pixel data is encoded in a **transfer syntax** (uncompressed, JPEG, JPEG 2000, High-Throughput JPEG 2000 and others); a viewer that cannot decode the stored transfer syntax shows nothing.

Digital pathology uses the same model. A **whole-slide image** is stored as DICOM VL Whole Slide Microscopy Image instances: a multi-resolution pyramid of tiles, so a viewer fetches only the tiles on screen. The files are very large and many scanners write proprietary formats by default, so check what each one can export before planning storage and conversion.

## Two transports: DIMSE and DICOMweb

### DIMSE (classic)

The original protocol runs over TCP between two **Application Entities** that know each other by AE title, host and port. IANA registers port 104 (historic) and 11112 for DICOM, and 2762 for DICOM over TLS. Operations include C-STORE (send), C-FIND (query), C-MOVE and C-GET (retrieve) and C-ECHO (connectivity test). DIMSE is everywhere inside hospitals. Two cautions: an AE title is a label, not authentication, and plain DIMSE is unencrypted, so use DICOM TLS or a VPN across any trust boundary. C-MOVE also needs the archive to know the destination in advance, which is a frequent cause of "query works, retrieve fails".

Scanners also use DIMSE for workflow. With **Modality Worklist**, the scanner queries (by C-FIND) for the procedures scheduled on it, usually from the radiology information system, so patient and order identifiers are selected rather than retyped. **Modality Performed Procedure Step (MPPS)** reports back what was actually performed. Keep both working when you put a gateway or cloud archive in the path.

### DICOMweb

DICOMweb (DICOM Part 18) offers the same functions as RESTful HTTPS services, which makes it the natural fit for cloud and browser-based viewers:

| Service | Verb | Purpose |
| --- | --- | --- |
| **STOW-RS** | POST | Store instances |
| **QIDO-RS** | GET | Query studies, series and instances; returns metadata, no pixels |
| **WADO-RS** | GET | Retrieve instances, metadata, individual frames or rendered images |

### Worked example: a study search

Find this year's CT studies for one patient, asking for the study description as an extra field:

```http
GET /dicomweb/studies?PatientID=MRN12345&ModalitiesInStudy=CT&StudyDate=20260101-20261231&includefield=00081030&limit=25
Accept: application/dicom+json
```

The response is a JSON array, one object per study, keyed by tag with a value representation (`vr`):

```json
[
  {
    "0020000D": { "vr": "UI", "Value": ["1.2.840.99999.1.1"] },
    "00080020": { "vr": "DA", "Value": ["20261103"] },
    "00080050": { "vr": "SH", "Value": ["ACC778899"] },
    "00080061": { "vr": "CS", "Value": ["CT"] },
    "00081030": { "vr": "LO", "Value": ["CT CHEST W CONTRAST"] },
    "00100020": { "vr": "LO", "Value": ["MRN12345"] }
  }
]
```

No pixels moved. The viewer then issues WADO-RS requests such as `GET /dicomweb/studies/1.2.840.99999.1.1/series/{series}/instances/{instance}/frames/1` only for what the user opens. Keeping search on QIDO-RS and fetching pixels lazily is the largest single lever on serving cost and latency.

```mermaid
flowchart LR
  Modality["Scanner<br/>(DIMSE)"] -->|"C-STORE"| Gateway["DICOM gateway<br/>(DIMSE to DICOMweb)"]
  Gateway -->|"STOW-RS"| Store["Cloud DICOM store"]
  Store -->|"QIDO-RS and WADO-RS"| Viewer["Zero-footprint viewer<br/>(OHIF)"]
  Store -->|"Retrieve"| ML["Imaging AI pipeline"]
  ML -->|"STOW-RS: SEG and SR results"| Store
```

**Default to DICOMweb for new cloud integrations**, and bridge to DIMSE at the edge where scanners and legacy PACS require it.

## Imaging in the wider record

**AI results belong in DICOM, next to the images.** An algorithm's output should be stored as standard objects so any PACS or viewer can show it and so it stays tied to the source by UID:

| Object | Carries |
| --- | --- |
| **Segmentation (SEG)** | Pixel or voxel masks, each segment labelled with coded anatomy and finding |
| **Structured Report (SR)** | Measurements and coded findings that reference the images they came from |
| **Presentation State** | Annotations and display settings without changing pixels |
| **Secondary Capture** | A screenshot. Easy to produce, impossible to query; avoid it as the only output |

The IHE **AI Results (AIR)** profile specifies how to encode and display results with these objects. See [medical imaging AI](../06-ai-ml/01-medical-imaging.md) for the model side.

**FHIR points at imaging; it does not hold it.** An `ImagingStudy` resource describes one DICOM study so that EHR and analytics systems can find it. The Study Instance UID goes in `identifier` with the system `urn:dicom:uid` and the value prefixed `urn:oid:`, and an `endpoint` says where to retrieve the pixels:

```json
{
  "resourceType": "ImagingStudy",
  "identifier": [{ "system": "urn:dicom:uid", "value": "urn:oid:1.2.840.99999.1.1" }],
  "status": "available",
  "subject": { "reference": "Patient/123" },
  "started": "2026-11-03T10:15:00Z",
  "endpoint": [{ "reference": "Endpoint/dicomweb-archive" }],
  "numberOfSeries": 4,
  "numberOfInstances": 612
}
```

The radiologist's interpretation is a `DiagnosticReport` that references the study. Join imaging to clinical data on patient identity and accession number, and expect both to need reconciliation ([identity matching](./13-patient-provider-identity.md)).

## De-identification

DICOM carries PHI in three places: header attributes, private vendor tags, and the pixels themselves (burned-in text on ultrasound and screen captures; a recognizable face in a head CT or MR reconstruction). DICOM Part 15, Annex E defines the **Basic Application Level Confidentiality Profile**, a per-attribute rule set (remove, replace with a dummy, replace UIDs consistently), plus options that trade privacy against usefulness:

| Option | Effect |
| --- | --- |
| Clean Pixel Data | Remove burned-in identifying text from pixels |
| Clean Recognizable Visual Features | Address identifiable features such as faces |
| Clean Graphics, Clean Structured Content, Clean Descriptors | Scrub overlays, SR content and free-text descriptions |
| Retain Longitudinal Temporal Information | Keep dates, full or shifted, so intervals survive |
| Retain Patient Characteristics | Keep age, sex, size and weight where analysis needs them |
| Retain Device Identity, Retain Institution Identity | Keep scanner or site, for example for bias analysis |
| Retain UIDs | Keep original UIDs (rarely appropriate outside the organization) |
| Retain Safe Private | Keep private tags known to hold no identifying data |

A de-identified object must set Patient Identity Removed (0012,0062) to `YES` and record the method used. The standard is explicit that applying a profile does not by itself make a data set de-identified: you still need a documented process, a decision on context and recipients, and, under [HIPAA](../03-compliance/04-deidentification-consent.md), one of its two methods: Safe Harbor (remove the listed identifiers, with no actual knowledge that the rest could identify someone) or Expert Determination (a qualified expert's documented re-identification risk assessment). In practice: replace UIDs with a consistent mapping so the study hierarchy survives, shift dates per patient, drop private tags unless listed as safe, and run pixel checks on modalities known for burned-in text.

## Cloud architecture concerns

The managed services (AWS HealthImaging, Google Cloud Healthcare API DICOM stores, Azure Health Data Services DICOM service) all expose DICOMweb, with differences worth checking. AWS HealthImaging, for example, organizes instances into image sets and adds its own APIs beside the DICOMweb ones. It returns frames in the [stored transfer syntax](https://docs.aws.amazon.com/healthimaging/latest/devguide/supported-transfer-syntaxes.html): High-Throughput JPEG 2000 lossless by default for most lossless input (a data store can be created with JPEG 2000 lossless instead), while lossy JPEG, lossy JPEG 2000 and HTJ2K, JPEG XL and video keep their original encoding. Viewers and model loaders must check `StoredTransferSyntaxUID`.

| Decision | Options | Trade-off |
| --- | --- | --- |
| Where pixels live | Managed DICOM service; object storage behind your own DICOMweb server (Orthanc, dcm4chee) | Managed removes operations and adds service-specific behaviour; self-hosted is portable and yours to run |
| Storage tier | Hot for recent studies; colder tiers for prior exams | Colder tiers cost less per gigabyte and add retrieval delay or fees. Radiologists need *priors* quickly, so pre-fetch relevant priors when a new order arrives |
| Compression | Lossless for diagnosis and AI training; lossy only by explicit clinical policy | Lossy saves storage and cannot be undone |
| Placement | Store, viewer back end and AI compute in one region | Cross-region and cross-cloud transfer of pixel data is slow and billed; move the compute to the data |
| Metadata index | Query the DICOM store; or extract headers to a lakehouse table | A header table makes cohort building cheap and must be kept in sync |

Check each provider's current pricing page before sizing: per-gigabyte rates, retrieval charges and request charges change, and the totals are dominated by archive size and retrieval pattern, not by ingest.

## Failure modes

- **Patient ID mismatch** between scanner, PACS and EHR, so studies attach to the wrong record or to none.
- **Duplicate or changed instances** after a re-send: the same SOP Instance UID with different content.
- **Transfer-syntax mismatch**: stored in a syntax the viewer or the model loader cannot decode.
- **De-identification that breaks the hierarchy**: UIDs replaced inconsistently, so series no longer belong to their study.
- **Burned-in PHI missed** because only headers were scrubbed.
- **Whole-study retrieval for one image**, multiplying cost and latency.
- **AI results as screenshots**, which cannot be measured, queried or corrected.
- **Private tags lost in conversion**, removing vendor data a downstream tool relied on.

## Lab

The [`hls-imaging-ai`](https://github.com/anothernoise/hls-imaging-ai) repository is a scaffold (build-out planned), so this exercise is self-contained and uses only public, already de-identified data.

1. Run a local [Orthanc](https://www.orthanc-server.com/) server with its DICOMweb plugin, and load one small collection from [The Cancer Imaging Archive](https://www.cancerimagingarchive.net/).
2. Issue a QIDO-RS study query with `curl` and `Accept: application/dicom+json`. Find the Study Instance UID and modality in the response by tag.
3. Open the study in the [OHIF viewer](https://ohif.org/) and watch the network tab: which requests are QIDO-RS and which are WADO-RS?
4. Read one file's header with a DICOM toolkit and list every attribute you would have to remove or replace under the Basic profile. Check Burned In Annotation (0028,0301) and Patient Identity Removed (0012,0062).
5. Write the `ImagingStudy` resource for the study, with the UID in the form shown above.

## Design guidance

- Use DICOMweb for anything new; confine DIMSE to the edge and protect it with TLS or a VPN.
- Search with QIDO-RS, fetch pixels lazily, and pre-fetch priors on order.
- Store AI output as SEG and SR, not screenshots, and write it back to the same archive.
- Publish an `ImagingStudy` per study so the clinical record can find the images.
- Treat de-identification as a pipeline with a named profile, a consistent UID map, pixel checks and a documented HIPAA method.
- Keep pixels, viewers and compute in one region, and extract headers to a queryable table for analytics.

## Check yourself

1. A clinician opens a list of 200 studies. Should it use QIDO-RS or WADO-RS, and why does that matter for cost?
2. Why is DICOMweb preferred over DIMSE for cloud architecture, and what two security properties does plain DIMSE lack?
3. Name three places PHI can hide in a DICOM object. Which options of the confidentiality profile deal with the pixels?
4. An AI model outlines a lung nodule and measures it. Which DICOM objects should carry the outline and the measurement?
5. How is a Study Instance UID written in a FHIR `ImagingStudy`, and where are the pixels?
6. Why should a de-identification tool replace UIDs with a consistent mapping instead of random values per file?

## Further reading

- [DICOM Part 18: Web Services](https://dicom.nema.org/medical/dicom/current/output/chtml/part18/PS3.18.html) · [DICOMweb overview](https://www.dicomstandard.org/using/dicomweb)
- [DICOM Part 15, Annex E: attribute confidentiality profiles](https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html)
- [FHIR ImagingStudy](https://hl7.org/fhir/R4/imagingstudy.html) · [IHE AI Results (AIR) supplement](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_Suppl_AIR.pdf)
- [AWS HealthImaging](https://docs.aws.amazon.com/healthimaging/latest/devguide/what-is.html) · [Google Cloud Healthcare API: DICOM](https://docs.cloud.google.com/healthcare-api/docs/concepts/dicom) · [Azure Health Data Services: DICOM service](https://learn.microsoft.com/en-us/azure/healthcare-apis/dicom/)
- [OHIF viewer](https://ohif.org/) · [Orthanc](https://www.orthanc-server.com/) · [The Cancer Imaging Archive](https://www.cancerimagingarchive.net/)
