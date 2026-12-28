# Medical imaging AI

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Describe the imaging-AI pipeline from DICOM study to inference to a result the radiologist actually sees.
- Place MONAI, pre-trained and foundation models, managed imaging stores and the IHE AI profiles in an architecture.
- Plan validation in four steps: standalone performance, reader study, silent-mode run on local data, and post-deployment monitoring.
- Anticipate the failure modes specific to imaging: site and scanner shift, wrong-series selection, shortcut learning and automation bias.
- Account for the regulatory status of imaging AI.

## The opportunity and the constraint

Medical imaging (radiology, pathology, ophthalmology, cardiology) is the most mature clinical AI domain. On FDA's public list of AI-enabled medical devices, as updated on 9 December 2026, 1,295 of the 1,709 entries (about 76%) have Radiology as the lead review panel. The data is [DICOM](../02-interoperability/02-dicom-imaging.md), the models are deep neural networks, and two constraints shape every design: software that informs diagnosis is usually a regulated [medical device](./05-fda-samd.md), and it is only used if its output appears inside the radiologist's existing tools (PACS, worklist, reporting system).

The pipeline and validation below are written for radiology. Digital pathology shares the principles but not the mechanics: whole-slide images are gigapixel files that are processed as tiles and aggregated to a slide-level result, stain and scanner variation take the place of modality and protocol differences, and the viewer is a pathology image management system rather than a radiology PACS.

```mermaid
flowchart TB
  PACS["PACS or DICOM store"] -->|"new study event"| Orch["Orchestrator:<br/>route by modality, body part"]
  Orch -->|"DICOMweb WADO-RS"| Pre["Select series, preprocess"]
  Pre --> Model["Model inference on GPU"]
  Model --> Enc["Encode result as DICOM<br/>(SR, SEG, key image)"]
  Enc -->|"STOW-RS or C-STORE"| PACS
  Enc --> WL["Worklist priority<br/>and report draft"]
  Model -.-> Log["Audit log: study, model version,<br/>output, latency"]
```

## The pipeline, stage by stage

1. **Trigger and route.** A new study arrives; an orchestrator reads DICOM header tags (modality, body part, study description) and decides which algorithm, if any, should run. The IHE *AI Workflow for Imaging* (AIW-I) profile standardizes this request-and-track step.
2. **Fetch and select the series.** A CT study may hold a scout, thin and thick reconstructions, and several kernels. Choosing the wrong series is one of the commonest silent failures; make selection rules explicit and log the series used.
3. **Preprocess.** Resample to the spacing the model expects, fix orientation, and normalize intensities (Hounsfield-unit windowing for CT). Use the same transform code as in training.
4. **Infer.** Run on a GPU close to the image store. 3D volumes are memory-hungry; sliding-window inference trades latency for memory.
5. **Encode the result as DICOM.** The IHE *AI Results* (AIR) profile (trial implementation, revision 1.3 of August 2025) converges on four object types: a Structured Report using template TID 1500 for findings and measurements, DICOM Segmentation for pixel regions, Parametric Map for per-voxel values, and Key Object Selection to mark the most relevant images. Results stored this way live in the study, display in any conformant viewer and survive a change of AI vendor. A proprietary overlay or a secondary-capture screenshot does none of that.
6. **Deliver into the workflow.** Raise the study's priority on the worklist, pre-populate measurements in the report, or show the overlay in the viewer. To the EHR, results travel as HL7 v2 or as FHIR `DiagnosticReport` and `Observation`.
7. **Log.** Record study and series identifiers, model name and version, output and timing for every run, including runs where the model declined to produce a result.

## Building blocks

- **MONAI** is the open-source PyTorch framework for medical-imaging deep learning (transforms, networks, training loops). The **MONAI Deploy App SDK** packages a model with DICOM loading and writing operators into a portable application package. MONAI is community-governed and maintained by engineers at [NVIDIA](../04-cloud-platforms/07-nvidia.md), NIH, King's College London and other institutions.
- **Proven segmentation baselines.** nnU-Net configures a segmentation pipeline automatically for a new dataset and is the baseline to beat; TotalSegmentator segments over a hundred anatomical structures in CT out of the box.
- **Managed imaging stores.** AWS HealthImaging, the DICOM store in Google's Cloud Healthcare API and the DICOM service in Azure Health Data Services expose DICOMweb to feed pipelines (see the [capability map](../04-cloud-platforms/00-overview-capability-map.md)).
- **Viewers.** OHIF and PACS viewers display SR and segmentation objects where radiologists already work.
- **Edge.** For intra-procedure or device-attached inference, [Holoscan](../04-cloud-platforms/07-nvidia.md) runs at the edge with low latency.

### Foundation models

Models pre-trained on large image and report collections change the build economics: you fine-tune or prompt instead of labelling tens of thousands of studies. Two families matter. *Promptable segmentation* models descended from the Segment Anything line segment a structure from a click or box. *Vision-language* models read an image and produce text; Google's open **MedGemma** family (MedGemma 2 as of December 2026, available on Hugging Face and in Google's model catalogue) accepts radiology, pathology, dermatology and ophthalmology images alongside clinical text.

The caveats are architectural. Google states that MedGemma is not clinical-grade and must be adapted and validated by the developer. A generated report can describe a finding that is not in the image, so the evaluation methods in [RAG for clinical & scientific data](./02-rag-clinical.md) apply in addition to the imaging metrics below. And a general-purpose model has no cleared intended use; building a product on it means doing the device work yourself.

## Validating an imaging model

Accuracy on the developer's test set is the start of the evidence, not the end.

1. **Standalone performance.** Test on studies from sites, scanners and time periods that were not used in training. Report sensitivity and specificity with confidence intervals at the chosen operating point; for detection, sensitivity against false positives per image; for segmentation, the Dice overlap. Break results down by scanner manufacturer, slice thickness, site, age and sex. The reference standard matters: a single radiologist's report is weaker than a consensus panel or pathology follow-up.
2. **Reader study.** Radiologists read the same cases with and without the AI, in a multi-reader multi-case design, to show that the human-plus-AI team is better or faster than the human alone. FDA's 2022 guidance on clinical performance assessment for computer-assisted detection devices addresses how such assessments support a 510(k).
3. **Silent mode on local data.** Before go-live, run the model on your own incoming studies with results hidden, and compare against the signed reports. This finds local problems (your scanner fleet, your protocols, your patient mix) that no vendor study can. The method is the same as for tabular models in [Machine learning on clinical data](./09-clinical-predictive-modeling.md).
4. **Post-deployment monitoring.** See below.

Report studies using the CLAIM checklist (2024 update) so that reviewers can find the data sources, reference standard and exclusions.

### Worked example: what a triage flag is worth

A hospital considers an intracranial-haemorrhage triage tool for its 200 head CTs a day. Assume, for illustration, 5% prevalence, sensitivity 0.92 and specificity 0.90 at the vendor's operating point.

| | Haemorrhage (10) | No haemorrhage (190) |
| --- | --- | --- |
| **Flagged** | 9.2 true positives | 19 false positives |
| **Not flagged** | 0.8 false negatives | 171 true negatives |

- Flags per day: 28.2. Positive predictive value: 9.2 / 28.2 = 33%. Two of every three flags are false.
- Missed per day: 0.8, or five to six a week, sitting unflagged in the normal queue.

Design consequences: this is acceptable for *prioritization*, where a radiologist still reads every study, and unacceptable for anything that removes a human read. The worklist must cap how long an unflagged study can wait, or the false negatives become slower reads than before the tool existed. And the local prevalence is the number to measure in silent mode: at 2% prevalence the same tool's PPV falls to about 16%.

## Failure modes

- **Site and scanner shift.** A chest-radiograph pneumonia model studied across three hospital systems performed worse on external data in three of five comparisons, and the network could identify which hospital system an image came from with over 99% accuracy for two of them, so it could exploit site-level prevalence instead of pathology (Zech et al., 2018). New scanners, reconstruction kernels and protocols produce the same effect inside one hospital.
- **Shortcut learning.** Laterality markers, portable-unit labels and burned-in text correlate with disease and are easy to learn. Inspect saliency maps critically and test with those regions masked.
- **Wrong input.** Wrong series, contrast phase or body part. Gate on DICOM tags and have the application refuse unsupported input instead of guessing.
- **Automation bias and alert fatigue.** Readers under time pressure may accept a wrong overlay; too many false flags and they ignore the tool. Measure both.
- **Orphaned results.** A result that never reaches PACS, or arrives after the report is signed, has no effect. Track time from study arrival to result availability against reporting turnaround.
- **Downtime.** If the AI service is down, studies must flow to the worklist as usual. Fail open.

**Monitoring signals.** Input drift from DICOM headers (manufacturer, model, kernel, slice thickness); the daily positive rate; agreement between the AI result and the signed report, obtained by applying [clinical NLP](./00-clinical-nlp.md) to the report; latency; and the fraction of studies rejected as unsupported.

## Architecture realities

- **Data volume and tiering.** Studies are large; keep compute co-located with the imaging store and tier cold studies (see [DICOM](../02-interoperability/02-dicom-imaging.md) and [cost](../01-foundations/03-tradeoffs-tco.md)).
- **De-identification has two layers.** Training data must be scrubbed of DICOM header identifiers, using the confidentiality profiles in DICOM PS3.15 Annex E, **and** of text burned into the pixels (see [de-identification](../03-compliance/04-deidentification-consent.md)).
- **Buy versus build.** Most hospitals buy cleared algorithms, often through a platform that handles routing and result delivery for many vendors. Building makes sense for research, for local quantification tasks and for manufacturers. The integration work in this chapter is needed either way.

## Regulatory reality

Imaging AI that informs diagnosis is typically [SaMD](./05-fda-samd.md). Triage, detection and diagnosis aids are different intended uses with different evidence expectations. Design for the regulated path from the start: fix the intended use, lock the model or manage change through a PCCP, keep the audit log, and plan the validation evidence. A research prototype and a cleared product are different builds. That is the US view: in the EU such software is regulated under the MDR, and if it needs a notified body it is also high-risk under the [EU AI Act](./06-eu-ai-act.md). FDA's list does not yet tag devices built on foundation models; the agency says it will explore how to identify them.

## Lab

[`hls-imaging-ai`](https://github.com/anothernoise/hls-imaging-ai) is a scaffold (README and architecture note; build-out planned), so use this self-contained exercise.

1. Run the MONAI `spleen_segmentation_3d` tutorial notebook (in `Project-MONAI/tutorials`, folder `3d_segmentation`) on a GPU runtime. Note the preprocessing transforms and the Dice score it reaches on the validation split.
2. Change one preprocessing step at inference only (for example the intensity window) and re-measure. You have reproduced training-serving skew.
3. On paper, design the result encoding for this model under IHE AIR: which object carries the mask, which carries the spleen volume, and what you would write to the audit log.
4. Repeat the triage calculation above for your own assumed prevalence and decide the maximum wait you would allow for unflagged studies.

## Design guidance

1. **Integrate into the worklist and report, using standard DICOM result objects.** Adoption and vendor portability both depend on it.
2. **Validate locally in silent mode before go-live**, by scanner and protocol, and compute PPV at your own prevalence.
3. **Make the application refuse unsupported input** and log the refusal.
4. **Fail open**: AI downtime must never block reading.
5. **Monitor header drift, positive rate and agreement with signed reports.**
6. **Treat foundation models as components to validate**, not as cleared products.
7. **Decide early whether you are building research software or a device.**

## Check yourself

1. Why is workflow integration (worklist and report) the deciding factor for imaging-AI adoption, and which DICOM objects does IHE AIR use to carry results?
2. What are the four validation steps, and what does a reader study show that standalone performance cannot?
3. In the worked example, why is a PPV of 33% acceptable for triage but not for autonomous reading, and what happens to PPV if prevalence drops?
4. What did the Zech et al. study show about models trained on data from few sites?
5. What two layers must de-identification address for imaging training data?
6. What does a vendor's "not clinical-grade" statement on a foundation model imply for your architecture?

## Further reading

- [FDA list of AI-enabled medical devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices) (FDA now titles the list "SI-enabled": "Super Intelligence" is the term federal agencies use for AI under Executive Order 14434)
- [IHE AI Results (AIR) profile](https://wiki.ihe.net/index.php/AI_Results) · [AIR supplement (PDF)](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_Suppl_AIR.pdf) · [AI Workflow for Imaging supplement (PDF)](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_Suppl_AIW-I.pdf)
- [MONAI](https://github.com/Project-MONAI/MONAI) · [MONAI Deploy](https://project-monai.github.io/deploy.html) · [MONAI tutorials](https://github.com/Project-MONAI/tutorials)
- [nnU-Net (Isensee et al., Nature Methods 2021)](https://doi.org/10.1038/s41592-020-01008-z) · [TotalSegmentator (Wasserthal et al., 2023)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10546353/)
- [MedGemma (Google Health AI Developer Foundations)](https://developers.google.com/health-ai-developer-foundations/medgemma)
- [Zech et al., "Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs" (PLOS Medicine, 2018)](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002683)
- [CLAIM: Checklist for Artificial Intelligence in Medical Imaging, 2024 update](https://pmc.ncbi.nlm.nih.gov/articles/PMC11304031/)
- [FDA guidance: Clinical Performance Assessment for Computer-Assisted Detection Devices Applied to Radiology Images (2022)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-performance-assessment-considerations-computer-assisted-detection-devices-applied-radiology)
- [DICOM PS3.15 Annex E: Attribute Confidentiality Profiles](https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html) · [AWS HealthImaging](https://aws.amazon.com/healthimaging/)
