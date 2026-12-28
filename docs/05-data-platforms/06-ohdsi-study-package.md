# OHDSI end-to-end: from cohort to calibrated evidence

> _Last reviewed: 2026-12-27 — see the [freshness policy](../appendix/maintenance.md)._

## Learning objectives

After this chapter you will be able to:

- Trace the OHDSI workflow from a concept set to a calibrated effect estimate, naming the tool used at each step.
- Explain what cohort diagnostics, study diagnostics and negative controls each catch, and read a calibration result.
- Describe how a Strategus analysis specification lets one study run at many sites, and what approvals each site still needs.
- List the platform and operational constraints an architect must plan for before a site can join a network study.

## A schema is not a study

The [OMOP CDM](../02-interoperability/04-omop-cdm.md) gives every institution the same tables and
vocabulary. That is necessary for evidence, but it is not sufficient. Observational data is noisy,
confounded and coded differently at every site, so the OHDSI community built a fixed sequence of
checks around the analysis itself. This chapter walks that sequence. The OMOP chapter introduces the
tools; [OMOP on the cloud](./01-omop-on-cloud.md) covers how to host the database they run against.

```mermaid
flowchart TB
  Concept["Concept set<br/>(standard concepts + descendants)"] --> Cohort["Cohort definition<br/>(ATLAS or Capr)"]
  Cohort --> Spec["Strategus analysis specification<br/>(JSON, versioned, frozen before any estimate)"]
  Spec -->|"runs locally"| DQ
  subgraph Site["At each network site (own OMOP CDM)"]
    DQ["DQD and Achilles<br/>(is this database fit for the study?)"] --> Diag["CohortDiagnostics<br/>(does the cohort behave here?)"]
    Diag --> Analysis["HADES analysis<br/>(CohortMethod, SCCS, PLP)"]
    Analysis --> NC["Negative controls<br/>and empirical calibration"]
  end
  NC -->|"aggregates only"| Evidence["Calibrated estimates<br/>plus diagnostics"]
```

**Version note (December 2026).** The current CDM is v5.5, released 25 August 2026. It adds seven
optional fields and three vocabulary-metadata tables and removes nothing, so a v5.4 study runs
unchanged. The CDM site lists DataQualityDashboard, Achilles, ATLAS and CohortDiagnostics as
supporting v5.5 at the "legacy" level only (everything that existed in v5.4), with support for the
new fields still in progress. Check the
[support table](https://ohdsi.github.io/CommonDataModel/) before a study depends on a v5.5 field.

## 1. Concept sets and cohort definitions

A **concept set** is a reusable expression over standard concepts. Each entry can include its
descendants, include mapped concepts, or be excluded. The Book of OHDSI's example includes
"Myocardial infarction" with descendants and excludes "Old myocardial infarction" with descendants.
Concept sets are built in **ATLAS** (or in code). **Athena** is something else: the site where you
browse and download the standardized vocabularies that the concept set refers to.

A **cohort definition** is a set of people who meet criteria for a period of time. It has a cohort
entry event, inclusion criteria with temporal logic relative to the index date, and an exit rule.
It is written against concept sets, never against raw source codes. A concept set that is too
broad pulls in unrelated patients. One that is too narrow drops real cases that the source-to-standard
mapping sent to a neighbouring concept.

## 2. Authoring: ATLAS, or code

**ATLAS** is the OHDSI web application for building concept sets and cohort definitions, and for
characterization and incidence analyses. A definition can be exported as JSON or as SQL for
the target database. Two HADES packages give a code-first route to the same JSON:
**Capr** builds definitions in R, and **CirceR** renders them to SQL or Markdown. The
**PhenotypeLibrary** package holds community-maintained definitions that are a better starting
point than a blank screen. Whichever route you use, the artifact to put under version control is
the cohort JSON.

## 3. Cohort diagnostics

**CohortDiagnostics** runs before a cohort is used in an analysis. The checks that find the most
problems are:

- **Incidence rate** across calendar years, age and gender. A step change around a coding
  transition points to a mapping problem, not an epidemic.
- **Index-event breakdown**: which concepts actually triggered cohort entry at this site.
- **Orphan concepts**: concepts present in the data that look as if they belong in the concept set
  but are not in it.
- **Inclusion statistics**: how many people each inclusion rule removes.
- **Visit context, cohort overlap and temporal characterization**: where the index event occurs,
  how cohorts relate, and what patients look like before and after index.

The same definition can behave sensibly at one site and badly at another because of local coding
practice. Diagnostics therefore run at every site, and the per-site output is a study result in its
own right.

## 4. Database fitness: DQD and Achilles in the study context

**Achilles** characterizes the whole database. The **DataQualityDashboard (DQD)** runs more than
3,500 checks organized by the Kahn framework (conformance, completeness, plausibility), and the CDM
working group states that it must be run before a database takes part in an OHDSI network study.
A database can pass DQD overall and still be unfit for one study, for example because drug exposure
history is too short for a five-year outcome. Two tools narrow the question. DQD accepts a
`cohortDefinitionId`, so the checks run on the study cohort only. **DbDiagnostics** builds a
database profile from Achilles and DQD output and tests it against the requirements of a specific
question.

## 5. HADES: the analysis packages

**HADES** (Health Analytics Data-to-Evidence Suite) is the set of R packages that do the
statistical work. The estimation and prediction packages are:

| Package | Design | Question it answers |
| --- | --- | --- |
| **CohortMethod** | New-user comparative cohort with large-scale propensity models | Does drug A change the risk of outcome X compared with drug B? |
| **SelfControlledCaseSeries** | Within-person comparison of exposed and unexposed time | Does risk rise after exposure, compared with the same person's other time? |
| **SelfControlledCohort** | Self-controlled, time before exposure as control | Is the outcome rate after exposure higher than before it? |
| **PatientLevelPrediction** | Supervised prediction model | What is this patient's risk of X in the next year? See [predictive modeling](../06-ai-ml/09-clinical-predictive-modeling.md). |
| **EvidenceSynthesis** | Meta-analysis across sites | What is the combined estimate when patient-level data cannot be pooled? |

The older CaseControl package is no longer supported and is not in the
[HADES package list](https://ohdsi.github.io/Hades/packages.html).

HADES packages reach the database through DatabaseConnector and SqlRender. As of December 2026 the
supported platforms include PostgreSQL, SQL Server, Oracle, Amazon Redshift, Google BigQuery,
Snowflake, Apache Spark (the dialect used for Databricks), Azure Synapse dedicated pools and DuckDB.
The [platform table](https://ohdsi.github.io/Hades/supportedPlatforms.html) also shows which are
exercised in HADES continuous integration. BigQuery, Snowflake, Spark and Synapse are supported but
are not marked as tested there, so budget time for dialect issues on those platforms.

CohortMethod also produces **study diagnostics** that decide whether an estimate may be reported at
all. Its default thresholds are:

| Diagnostic | Default threshold | What a failure means |
| --- | --- | --- |
| Standardized difference of means (covariate balance) | at most 0.1 for every covariate | Groups still differ after propensity adjustment |
| Equipoise | at least 0.2 | Too few patients could plausibly have received either treatment |
| Minimum detectable relative risk (MDRR) | at most 10 | The study is too small to detect a realistic effect |
| Expected absolute systematic error (EASE) | at most 0.25 | Negative controls show too much residual bias |

The thresholds decide whether an analysis passes or fails diagnostics when results are exported.
Agree them in the protocol before anyone sees an effect estimate, and do not report an estimate
from an analysis that failed.

## 6. Negative controls and empirical calibration

A p-value from the outcome model reflects random error only. It says nothing about confounding or
measurement error. OHDSI measures that systematic error with control questions whose answer is known.

1. **Negative controls** are exposure-outcome pairs believed to have no causal relationship. Run the
   identical analysis on each. An unbiased method would return estimates scattered around a
   relative risk of 1.
2. **P-value calibration** fits an **empirical null distribution** to the negative-control
   estimates. The calibrated p-value is the probability of the observed estimate under that
   null, so it accounts for systematic as well as random error. Negative controls are enough for this step.
3. **Confidence-interval calibration** needs to know how error changes when the true effect is
   not 1. Either you assume it does not change (and convert the null into an error model), or
   you estimate it from **positive controls**. Real positive controls are scarce, so OHDSI creates
   synthetic ones by injecting simulated outcomes on top of negative controls.

### Worked example: one estimate, before and after

The EmpiricalCalibration package ships the data from a replication of a published comparison of
dabigatran with warfarin for gastrointestinal bleeding, run without confounding adjustment.

```r
library(EmpiricalCalibration)
data(southworthReplication)

est      <- southworthReplication[is.na(southworthReplication$trueLogRr), ]
controls <- southworthReplication[!is.na(southworthReplication$trueLogRr), ]
negatives <- controls[controls$trueLogRr == 0, ]

computeTraditionalCi(est$logRr, est$seLogRr)          # RR 0.70 (0.61 to 0.80)

null <- fitNull(negatives$logRr, negatives$seLogRr)   # negative controls only
calibrateP(null, est$logRr, est$seLogRr)

model <- fitSystematicErrorModel(controls$logRr, controls$seLogRr, controls$trueLogRr)
exp(calibrateConfidenceInterval(est$logRr, est$seLogRr, model)[, 1:3])
                                                      # RR 0.73 (0.48 to 1.11)
```

The uncalibrated interval excludes 1 and looks like a clear protective effect. The calibrated
interval includes 1. The point estimate barely moved; what changed is the honest width of the
uncertainty once this design's demonstrated error on this database is counted. Report the
calibrated result, and publish the control estimates beside it.

## 7. The study as a specification: Strategus

**Strategus** is an R package that coordinates and executes HADES modules. The study itself is an
**analysis specification saved as JSON**. It holds shared resources (cohort definitions and the
negative-control outcome set) and one settings block per module. Sites install Strategus, receive
the JSON and a pinned `renv.lock`, and run it against their own CDM.

```r
library(Strategus)

# Study lead: compose the specification once
cg <- CohortGeneratorModule$new()
cd <- CohortDiagnosticsModule$new()
spec <- createEmptyAnalysisSpecifications() |>
  addSharedResources(cg$createCohortSharedResourceSpecifications(cohortDefinitionSet)) |>
  addSharedResources(cg$createNegativeControlOutcomeCohortSharedResourceSpecifications(
    negativeControlOutcomeCohortSet = ncoCohortSet,
    occurrenceType = "all", detectOnDescendants = TRUE)) |>
  addModuleSpecifications(cg$createModuleSpecifications(generateStats = TRUE)) |>
  addModuleSpecifications(cd$createModuleSpecifications(runOrphanConcepts = TRUE))
ParallelLogger::saveSettingsToJson(spec, "analysisSpecification.json")

# Each site: local settings, then execute
settings <- createCdmExecutionSettings(
  workDatabaseSchema = "scratch", cdmDatabaseSchema = "cdm",
  cohortTableNames = CohortGenerator::getCohortTableNames("study_cohort"),
  workFolder = "work", resultsFolder = "results", minCellCount = 5)
execute(connectionDetails = connectionDetails,
        analysisSpecifications = ParallelLogger::loadSettingsFromJson("analysisSpecification.json"),
        executionSettings = settings)
```

The example stops at cohort generation and diagnostics. An effect-estimation study adds
`CohortMethodModule` settings, and `EvidenceSynthesisModule` settings to combine sites; see
[creating an analysis specification](https://ohdsi.github.io/Strategus/articles/CreatingAnalysisSpecification.html).

Each module writes its results as CSV files on purpose, so the site analyst can read them before
anything is sent. `minCellCount` masks counts below the threshold. Patient-level data is never pooled; the
coordinating site receives aggregate files and combines them, typically with EvidenceSynthesis.

**What this does not remove.** The Book of OHDSI notes that many organizations do not require a
data-sharing agreement for aggregate results, but some do. Every site still does its own due
diligence: review of the public protocol, Institutional Review Board approval or exemption where
required, a check of the output against local small-cell rules, and sign-off on the transfer method.
The distributed design removes the transfer of patient-level data. It does not remove governance.

## 8. Where studies fail in practice

| Failure | How it shows up | Mitigation |
| --- | --- | --- |
| Vocabulary versions differ between sites | The same concept set resolves to different concepts | Record the vocabulary version in the results; refresh from Athena before the study |
| R environment drift | Module errors or different numbers at one site | Restore the pinned `renv.lock`; run in a container image shared with the specification |
| Scratch schema not writable | Cohort generation fails | Provision a work schema with create-table rights; the CDM schema stays read-only |
| Too few negative controls with data | Unstable empirical null | Choose controls by prevalence so enough of them have outcomes at each site |
| Diagnostics relaxed after unblinding | Result cannot be defended | Fix thresholds in the protocol and keep the failed-diagnostic record |
| Small counts in result files | Site refuses to release results | Review the CSVs locally; set `minCellCount` to the site's own rule |

How regulators weigh this kind of evidence, including the FDA real-world evidence guidances, ICH
M14 and the EMA's DARWIN EU network (which runs on OMOP), is covered in
[RWD and RWE](./02-rwd-rwe.md).

## Lab

No lab repository is attached to this chapter. Steps 1 to 3 need only R and one CRAN package.
Step 4 is optional and also needs Java and the Strategus package from GitHub.

1. Install `EmpiricalCalibration` and run the worked example in section 6. Confirm the two intervals.
2. Replace `fitSystematicErrorModel(...)` with `convertNullToErrorModel(null)`. State the assumption
   you just made and compare the calibrated interval.
3. Run `plotCalibrationEffect(negatives$logRr, negatives$seLogRr, est$logRr, est$seLogRr, null)`.
   Count roughly how many negative controls fall in the "significant" region of the uncalibrated plot.
4. Install `Eunomia` (a simulated CDM on SQLite) and `Strategus`, then follow the
   [Execute Strategus](https://ohdsi.github.io/Strategus/articles/ExecuteStrategus.html) article.
   List the result files each module wrote and mark any column you would review before release.

## Design guidance

1. **Version the cohort JSON and the analysis specification**, not screenshots of ATLAS.
2. **Run CohortDiagnostics at every site** and treat a misbehaving cohort as information about that site.
3. **Gate on database fitness per study**, using cohort-scoped DQD or DbDiagnostics.
4. **Pre-specify diagnostics thresholds** and report which analyses failed them.
5. **Always include negative controls**; add synthetic positive controls when you report intervals.
6. **Give each site a container, a read-only CDM grant and a writable scratch schema** before the study starts.
7. **Plan governance per site.** Aggregate-only results shorten the process; they do not replace it.

## Check yourself

1. Where is a concept set built, and what is Athena for?
2. A cohort's incidence is five times higher at one site than at the others. Which tool shows this,
   and which two of its outputs help explain it?
3. Why are negative controls enough to calibrate a p-value but not, without an assumption, a
   confidence interval?
4. In the worked example, what changed between the uncalibrated and calibrated result, and which
   should be reported?
5. What is the Strategus "study" artifact, and what must a site still obtain before running it?
6. Name two HADES-supported platforms that are not marked as tested in continuous integration.

## Further reading

- [The Book of OHDSI: defining cohorts](https://ohdsi.github.io/TheBookOfOhdsi/Cohorts.html) · [method validity](https://ohdsi.github.io/TheBookOfOhdsi/MethodValidity.html) · [network research](https://ohdsi.github.io/TheBookOfOhdsi/NetworkResearch.html)
- [HADES packages](https://ohdsi.github.io/Hades/packages.html) · [supported platforms](https://ohdsi.github.io/Hades/supportedPlatforms.html)
- [CohortDiagnostics](https://ohdsi.github.io/CohortDiagnostics/) · [CohortMethod diagnostic thresholds](https://ohdsi.github.io/CohortMethod/reference/createCmDiagnosticThresholds.html)
- [DataQualityDashboard](https://ohdsi.github.io/DataQualityDashboard/) · [DbDiagnostics](https://ohdsi.github.io/DbDiagnostics/)
- [EmpiricalCalibration](https://ohdsi.github.io/EmpiricalCalibration/) · [confidence-interval calibration vignette](https://ohdsi.github.io/EmpiricalCalibration/articles/EmpiricalCiCalibrationVignette.html)
- [Strategus](https://ohdsi.github.io/Strategus/) · [creating an analysis specification](https://ohdsi.github.io/Strategus/articles/CreatingAnalysisSpecification.html) · [study repository template](https://github.com/ohdsi-studies/StrategusStudyRepoTemplate)
- [OMOP CDM v5.5 changes](https://ohdsi.github.io/CommonDataModel/cdm55Changes.html)
- [OMOP Common Data Model](../02-interoperability/04-omop-cdm.md) · [Real-world data and evidence](./02-rwd-rwe.md)
