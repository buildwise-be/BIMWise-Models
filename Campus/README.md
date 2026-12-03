# README — BIMWise Models: Campus

**Architecture and structure:** final public reference release\
**Model version:** November 2026\
**Project owner:** Buildwise\
**Technical systems (phase 4):** private; closed review for comments\
**Planned technical systems publication:** spring 2027\
**Buildwise contact:** [digitalconstruction@buildwise.be](mailto:digitalconstruction@buildwise.be)

This folder contains the **final November 2026 public reference release of the architecture and structure models** for **BIMWise Models: Campus**, developed by Buildwise.

Explore the Campus reference models, their development phases and the information attached to model objects in this looping **108-second preview**. [Watch or download the video (720p, 9 MB)](media/20261130-bimwise-campus-loop-108s-720p.mp4?raw=true).

![Animated overview of the Campus reference models (108-second loop)](media/20261130-bimwise-campus-loop-108s.gif)

The phase 4 technical systems models remain **private** during a separate **closed review for comments** and are not included in this public release. Their publication is planned for **spring 2027**.

Corrections and improvement suggestions remain welcome for the published architecture and structure models. Buildwise reviews these suggestions and may incorporate accepted changes in subsequent documented updates. Sections 7 and 8 explain how to submit feedback and how corrections are incorporated.

---

## 1. Purpose of the project

Buildwise is developing a set of BIM reference models for the Belgian construction sector.

The models represent a fictitious school context, focused on a gymnasium and adjacent rooms. They are intended to provide a realistic test environment, without being tied to an actual construction project.

The objective is to make available a high-quality BIM sandbox that can be used for:

- training and education;
- demonstrations;
- research;
- testing BIM use cases;
- testing tools, methods and workflows;
- testing IFC-based workflows;
- data-structure validation;
- experiments involving classification, IDS, AI, algorithms or other digital construction use cases.

The models aim to be:

- plausible from a modelling perspective;
- exemplary from a data-structuring perspective;
- relevant for the Belgian construction context;
- reusable by different types of stakeholders, including researchers, designers, contractors, developers, teachers, manufacturers, public organisations and research centres.

---

## 2. Folder content

The public repository groups the architecture and structure models by project phase. IFC and Revit files are stored together in each phase folder:

```text
Campus/
├── Architecture-Structure/
│   ├── PHASE 1/
│   ├── PHASE 2/
│   ├── PHASE 3/
│   └── PHASE 4/
├── media/
└── README.md
```

The two formats are:

- **RVT**: native Revit models;
- **IFC**: IFC exports intended for testing, exchange, openBIM workflows and validation independently from the authoring software.

Filenames follow the convention `BW_<discipline>_RVT25_PHASE<phase>.<extension>`, for example `BW_STR_RVT25_PHASE4.ifc` and `BW_STR_RVT25_PHASE4.rvt`. `RVT25` indicates that the Revit models are saved in Revit 2025 format. The IFC files are IFC4 exports (Reference View 1.2).

Phase 1 contains a single combined model. From phase 2 onwards, the models are separated by discipline:

| Code | Discipline | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|---|---|:---:|:---:|:---:|:---:|
| `MULTI` | Architecture and structure, combined | IFC, RVT | | | |
| `FAC` | Facade | | IFC, RVT | IFC, RVT | IFC, RVT |
| `INT` | Interior | | IFC, RVT | IFC, RVT | IFC, RVT |
| `STR` | Structure | | IFC, RVT | IFC, RVT | IFC, RVT |
| `LAN` | Landscape | | IFC, RVT | IFC, RVT | IFC, RVT |
| `FAC-INT` | Facade and interior, combined in one IFC file | | IFC only | | |

All model files published here are available under `Architecture-Structure/`. The technical systems models are private and excluded from the public repository and its downloads. See section 5 for their review and publication status.

### 2.1 How to download the files

The public architecture and structure model collection or individual files can be downloaded directly from GitHub.

To download the complete repository without using Git:

1. open the main page of the repository;
2. select **Code** and then **Download ZIP**;
3. extract the downloaded archive;
4. open `Campus/Architecture-Structure/` and select the required project phase; the IFC and Revit files are available together in that phase folder.

To download a single model, open the required project-phase folder, select the model file on GitHub, and choose **Download raw file**. Large BIM files cannot always be previewed in the browser, but they can still be downloaded using this option.

To view a downloaded IFC model without installing any software, see the guide [Open a BIMWise Models file in a free online IFC viewer](../guides/ifc-viewer/ifc-viewer-guide-EN.md), also available in [French](../guides/ifc-viewer/ifc-viewer-guide-FR.md) and [Dutch](../guides/ifc-viewer/ifc-viewer-guide-NL.md).

Users familiar with Git can clone the complete repository instead:

```bash
git clone https://github.com/buildwise-be/BIMWise-Models.git
```

A cloned repository can later be updated to the latest available version by running `git pull` from its local folder. Before reusing or redistributing any model, consult the licence and model-status information in this README.

---

## 3. Explanation of the phases

The models are organised according to a phase-based logic similar to a real project development process. The geometric detail, information content and data structure evolve from one phase to another.

### Phase 1 — Preliminary design

Phase 1 corresponds to an early-stage model.

It represents a preliminary project situation, with a global or combined model, limited detail and a relatively general data structure. It can be used to test early-stage use cases related to project understanding, volume, general design principles and initial classification.

### Phase 2 — Developed preliminary design

Phase 2 corresponds to a more developed design stage.

The models start to become more structured by discipline. Geometry, objects and associated information are enriched to allow more precise testing, especially regarding classification, data consistency and interoperability.

### Phase 3 — Permit, final design and tender stage

Phase 3 corresponds to a more detailed project stage.

The models are intended to simulate an information level compatible with coordination, tendering, analysis and preparation for execution. Classification and alphanumeric information are more developed than in the previous phases.

### Phase 4 — Execution / As-built

Phase 4 corresponds to the most advanced level of this model set.

It aims to represent a situation close to an execution model or a model enriched with as-built type information. Additional information may be included to enable more advanced tests related to data structuring, analysis and validation.

These models remain reference and test models. They should not be considered contractual execution documents or used as the sole basis for technical, regulatory or construction decisions without specific verification.

---

## 4. Modelling and data-structuring criteria

The models are intended to illustrate a coherent data structure aligned with the practices and reference frameworks used by Buildwise.

The following criteria guided the modelling and structuring approach.

### 4.1 BIMids

The models are structured according to [BIMids](https://www.bimids.eu/be-en) recommendations where applicable.

This concerns, among other aspects:

- object categories;
- expected properties;
- information structure;
- mapping to IFC classes;
- Level of Information Need;
- use-case-based compliance checks.

### 4.2 IFC and Revit formats

The models are provided in two formats:

- **Revit / RVT**, to allow analysis and adaptation in the authoring environment;
- **IFC**, to support exchange, validation, interoperability testing and use in other tools.

The IFC files are intended to be used as test material for:

- independent model viewing;
- checking IFC classes;
- checking Property Sets;
- testing IDS rules;
- testing exchanges between software tools;
- demonstrating openBIM workflows.

### 4.3 SfB classification

The model objects are classified using **SfB**, with a level of precision adapted to each phase.

The objective is to enable realistic classification tests in a progressive BIM process, from early design stages to more detailed project stages.

For background on the classification, see [Ketenstandaard's SfB reference](https://ketenstandaard.nl/sfb-facts/).

In the IFC files, the classification system is labelled "Uniformat" because of a Revit export setting. The classification codes themselves are SfB codes.

### 4.4 Generic N.A.A.K.T materials

Materials are intended to be generic and without manufacturer references.

The purpose is to use material names that are consistent with the **N.A.A.K.T** library, in order to provide a neutral, reusable and exploitable reference model.

### 4.5 BERSen naming

Elements and information are intended to follow a naming logic consistent with **BERSen**, with English names and abbreviations where applicable.

This approach aims to improve readability, consistency and reusability of the models.

### 4.6 Use cases and Level of Information Need

The models are intended to support several use cases, including:

- minimum requirements;
- architectural design;
- structural design;
- fire-safety-related use cases;
- preparation for future technical systems use cases.

When information is unknown, not relevant or not expected for a given phase, it may be absent, empty or undefined. This can also be part of the review and feedback.

### 4.7 Fire-safety-related data

Some elements may contain fire-safety-related information, depending on the applicable use cases.

This information may include:

- fire rating;
- emergency exits;
- fire compartments;
- specific properties added to spaces or relevant building elements.

These data are provided to support tests related to structuring, checking and validation. They should be reviewed critically.

### 4.8 IDS and validation

The models are intended to be used with **Information Delivery Specification (IDS)** checks.

IDS files can be used to verify the presence, structure and sometimes the value of specific information expected in IFC models.

Feedback on IDS rules, validation results, inconsistencies, false positives or false negatives is especially useful.

---

## 5. Status of technical systems

The **phase 4 technical systems models are private and currently in a closed review for comments**. They are shared separately with invited reviewers and are excluded from this public repository and its downloads.

Their **publication is planned for spring 2027**, following the review and any resulting corrections.

The technical systems scope may cover, among other aspects:

- HVAC;
- sanitary systems;
- electrical systems;
- sprinklers;
- terminal equipment;
- elements relevant to coordination or fire-safety use cases.

Review comments will help identify modelling, data-structure and coordination improvements before publication.

---

## 6. Licence and rights of use

The architecture and structure models published in this public repository are made available under the following licence:

**Creative Commons Attribution 4.0 International — CC BY 4.0**

This licence allows, under its conditions:

- sharing the files;
- copying them;
- adapting them;
- modifying them;
- using them for demonstrations, research, education or testing;
- reusing them, including for commercial purposes.

The main conditions are:

1. Buildwise must be correctly credited;
2. modifications must be indicated;
3. a link to the CC BY 4.0 licence must be provided.

Recommended attribution wording:

```text
© 2026 Buildwise — BIMWise Models: Campus
```

or, when reused in a document, tool or publication:

```text
Source: Buildwise, BIMWise Models: Campus, CC BY 4.0 licence.
```

Licence link:

```text
https://creativecommons.org/licenses/by/4.0/
```

This licence statement applies to the architecture and structure models published in this repository. The private phase 4 technical systems models undergoing closed review are not part of this public release.

---

## 7. Corrections and improvement suggestions

The architecture and structure models are final reference models. Buildwise welcomes reports of errors and suggestions for improvements, which are assessed for possible inclusion in subsequent updates. Comments on the phase 4 technical systems models are collected separately through the closed review.

Feedback can address any relevant aspect, including:

- modelling errors or inconsistencies;
- geometry issues;
- inconsistencies between RVT and IFC files;
- incorrect or debatable IFC classes;
- missing, incorrect or poorly structured IFC properties;
- SfB classifications to be corrected;
- generic materials to be improved;
- object or type names to be clarified;
- data structuring;
- relevance of the information included in each phase;
- geometric level of detail;
- Level of Information Need;
- consistency between phases;
- IDS validation results;
- use cases that should be better covered;
- ideas for future applications;
- specific needs for training, research, demonstrations or tool testing.

---

## 8. How to submit and incorporate feedback

### 8.1 Submitting a correction or suggestion

Send corrections, suggestions and supporting evidence to [digitalconstruction@buildwise.be](mailto:digitalconstruction@buildwise.be).

To make feedback easier to process, please structure comments as much as possible using the following format:

```text
Model version or commit:
Relevant phase:
Relevant discipline or file:
Relevant format: RVT / IFC / both
Relevant object, if known:
IFC GUID or Revit Element ID, if available:
Observed issue:
Potential impact:
Suggested correction and rationale:
Steps to reproduce, if applicable:
Screenshot, BCF topic or validation report, if available:
```

### 8.2 Incorporating accepted corrections

Buildwise reviews each suggestion to determine whether a correction is needed. Accepted corrections are incorporated through the following process:

1. identify the affected model files, project phases and objects, and record the accepted correction;
2. apply the change in the relevant Revit source model or IFC export configuration, as appropriate;
3. regenerate affected IFC exports where needed and check their consistency with the corresponding Revit models;
4. verify the affected geometry, properties, SfB classification and applicable IDS requirements;
5. publish the corrected files using the existing filename and phase-folder conventions, update the model-version information, and document the correction in the commit message or release notes.

### 8.3 Closed review of technical systems models

Invited reviewers of the phase 4 technical systems models should follow the separate submission instructions provided for that closed review. Publication of these models is planned for spring 2027.

---

## 9. Known limitations and precautions

These models are reference and test models. They do not represent an actual execution project.

They should not be used without further verification to:

- dimension a building or building element;
- justify regulatory compliance;
- produce contractual documentation;
- prepare an official cost estimate;
- make technical decisions without additional checks.

Some modelling or information choices may be simplified, debatable or deliberately adapted in order to test specific use cases.

The presence of information in the model does not necessarily mean that it has the status of a technical validation. Reported issues and validation findings can help improve subsequent model updates.

---

Thank you for your review and contributions.
