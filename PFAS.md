# PFAS Non-Targeted LC-HRMS Screening

## Background

PFAS (per- and polyfluoroalkyl substances) are a very large family of man-made chemicals built around strong carbon–fluorine bonds. Based on the global definition, any chemical with a CF₃ or isolated CF₂ group are PFAS. This can be found in daily items such as non-stick pans, water/oil repellent clothes, food packaging and firefighting foams, which are extremely durable.

### Environmental impact

I looked up the relevant impacts on Google and some papers, specifically as follows:

| Impact       | Argument                                                                                                                                                                                                            | Source                                                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Persistance  | PFAS can travel far from where they’re released and end up in drinking-water sources, soils, wildlife, and people. A US Geological Survey study estimated ~45% of US tap water contains one or more PFAS.           | [USGS](https://www.usgs.gov/news/national-news-release/tap-water-study-detects-pfas-forever-chemicals-across-us)                                          |
| Health Harms | Epidemiology links several PFAS (like PFOA/PFOS) to high cholesterol, thyroid disease, pregnancy-induced hypertension, ulcerative colitis, reduced vaccine response, immunotoxicity, and kidney/testicular cancers. | [ATSDR](https://www.atsdr.cdc.gov/pfas/hcp/clinical-overview/index.html)<br/>[PUBMED](https://pubmed.ncbi.nlm.nih.gov/32950793/)                          |
| Everywhere   | There are thousands of PFAS, many are unmonitored or unknown, and present in mixtures. That complexity makes routine testing miss a lot and demands advanced methods like LC-HRMS for non-target screening.         | [FluoroMatch 2.0—making automated and comprehensive non-targeted PFAS annotation a reality](https://link.springer.com/article/10.1007/s00216-021-03392-7) |

### Regulation

| Regulation          | Argument                                                                                                                                                                                                                               | Source                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Drinking water      | In April 2024 the US EPA set enforceable drinking-water limits: 4 ppt for PFOA and PFOS, 10 ppt for PFHxS, PFNA and GenX (HFPO-DA). Plus a Hazard Index for mixtures including PFBS. Water systems must monitor and treat accordingly. | [EPA](https://www.epa.gov/sdwa/and-polyfluoroalkyl-substances-pfas)                                                                          |
| Settlements         | Companies have agreed to multi-billion-dollar settlements to help clean drinking water.                                                                                                                                                | [Reuters](https://www.reuters.com/legal/government/us-states-withdraw-objections-3ms-103-billion-pfas-settlement-2023-08-29/)                |
| Fluorine-free foams | The EU has adopted restrictions on PFAS-based foams, and the US is qualifying fluorine-free foams for replacement as agencies phase out AFFF.                                                                                          | [Reuters](https://www.reuters.com/sustainability/boards-policy-regulation/eu-restricts-use-forever-chemicals-firefighting-foams-2025-10-03/) |

## MS1 And MS/MS in PFAS non-target LC-HRMS/MS

In PFAS non-target LC-HRMS/MS, MS1 full-scan discovers and prioritizes candidates (exact mass, isotope/adducts, RT, homologous series, CF₂-normalized KMD), MS/MS provides structural evidence (diagnostic fragments/neutral losses, rule-based and library matches) to raise identification confidence. The workflow is first discover by MS1, than MS/MS confirmation.

### The role of MS1

| Key Points                                 | Argument                                                                                                                                                                                                                                                 |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Workflow Requirement                       | Standard PFAS workflow such as FluoroMatch 2.0 requires at least one MS1 full-scan file                                                                                                                                                                  |
| Efficiency                                 | Based on Exact mass, RT (retention time) and blank-filtering, MS1 can quickly narrow down the candidate set                                                                                                                                              |
| Homologous series & CF₂-KMD                | Using CF₂ as the mass ruler aligns PFAS homologs as horizontal lines in a KMD plot (Each additional CF₂ group adds ~50 Da, forming a homologous series), quickly flagging candidates for MS/MS confirmation                                              |
| MD/C vs m/C strategy                       | using only MS1 full-scan data: exact mass (to get mass and mass defect) and isotope intensities (to estimate carbon count) to compute MD/C and m/C so PFAS candidates cluster in a characteristic region. That provides MS1 discovery and prioritization |
| Isotopes & adducts help assign ion species | MS1 isotope/addition species aid in distinguishing between chemical formulas and ionic species, preventing the misinterpretation of additions as distinct compounds.                                                                                     |

### The role of MS/MS

| Key Points                       | Argument                                                                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Diagnostic ions & neutral losses | PFAS (especially PFSAs & PFCAs) can produce structural diagnostic fragments such as m/z 80 [SO₃⁻] & m/z 99 [FSO₃⁻], it's the key to rapid grouping and comfirmation |
| Rule & Spectral library          | Rule and library based annotation with PFAS-specific fragment/substructure relationships and large MS/MS libraries                                                  |

## Why untargeted LC-HRMS

Since PFAS are a very large family of man-made chemicals, and kept evolving and highly mixed. Targeted panels only see the few compounds on the list. Untargeted LC–HRMS is needed to discover unknowns, new chemistries, precursors, and transformation products that drive exposure and risk.

| Argument                                                                                                                                                                                                              | Source                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| PFAS is defined broadly, so the chemical space is huge and keeps changing, which is far beyond typical targeted panels.                                                                                               | [OECD](https://one.oecd.org/document/ENV/CBC/MONO%282024%295/en/pdf)                                               |
| Mass-balance studies often find that known, measured PFAS explain only a fraction of total extractable organic fluorine (EOF), meaning unknown or unlisted PFAS are present.                                          | [ACS Publications](https://pubs.acs.org/doi/10.1021/acs.est.3c02718)                                               |
| Non-targeted work on firefighting foams and impacted groundwater discovered 40 classes of PFAS, which is far more than standard panels, showing why broad discovery is needed                                         | [PubMed](https://pubmed.ncbi.nlm.nih.gov/28098989/)                                                                |
| Precursors can oxidize or transform into other PFAS (often more persistent acids), so targeted lists miss important contributors                                                                                      | [The White House](https://bidenwhitehouse.archives.gov/wp-content/uploads/2023/03/OSTP-March-2023-PFAS-Report.pdf) |
| The 2024 US EPA rule set strict MCLs (Maximum Contaminant Level) for individual PFAS and also a Hazard Index MCL for mixtures (PFHxS, PFNA, HFPO-DA/GenX, PFBS), which demands a wider view than short analyte lists. | [EPA](https://www.epa.gov/sdwa/and-polyfluoroalkyl-substances-pfas)                                                |
| A USGS study estimated ~45% of US tap water contains one or more PFAS but tested only 32 types, which means that real-world exposure exceeds common target panels.                                                    | [USGS](https://www.usgs.gov/news/national-news-release/tap-water-study-detects-pfas-forever-chemicals-across-us)   |

## PFAS Untargeted Workflow

**Overview**
<img width="2101" height="4852" alt="Untitled diagram-2025-11-17-015204" src="https://github.com/user-attachments/assets/a221532f-3086-469e-952e-084003fab656" />

Convert RAW→mzML (msconvert), extract/align features and link MS/MS with MZmine (DDA) or MS-DIAL (DIA) and apply blanks/QC. Pre-filter PFAS via CF₂-KMD, homolog series, diagnostics (MZmine/MS-DIAL) or PFΔScreen, then send suspects to (optional) GNPS, run SIRIUS/MetFrag/CFM-ID and (optional) DeePFAS. FluoroMatch Modular consolidates DB/KMD/homologs/diagnostics/in-silico into A–E grades, outputs the evidence matrix/final list, and triggers re-acquisition if needed.

**Complete**
<img width="2644" height="5662" alt="Untitled diagram-2025-11-17-015033" src="https://github.com/user-attachments/assets/4df2afbc-886b-4865-920f-3c875be46fa3" />

### MZmine CLI

> Here I use Windows as a reference, make sure to add mzmine.exe & mzmine_console to path, or run the console in the same directory

login (GUI)

```powershell
.\mzmine.exe login
```
<img width="2560" height="1009" alt="Snipaste_2025-11-15_12-19-26" src="https://github.com/user-attachments/assets/e41e9879-5a1d-4253-aab9-4262e0507dbc" />

login (console)

```powershell
.\mzmine_console.exe -login
```

open web-login

<img width="2560" height="911" alt="Snipaste_2025-11-15_12-25-30" src="https://github.com/user-attachments/assets/a6080ce2-b705-4f38-85ca-db757edec77c" />

This will generate a .mzuser file in the system users directory (.mzmine/users/)

#### Batch Mode

Open GUI, Project → Batch mode→set up configuration→save→get a .mzbatch file

Cli automatic workflow

```powershell
.\mzmine_console.exe -user [mzuser file path] - bath [mzbatch file path] -input [input mzML file path] -output [output path]
```

This will get:

- A feature table (.mzTab-M)

- Feature-Driven MS/MS (mgf)

**Conclusion**

MZmine turns raw spectra from LC–HRMS into clean, usable, reproducible feature tables and MGFs, it's the starting point and foundation for the entire PFAS untargeted process.

### MS-DIALe

Using DIA as an example

convert raw data to .abf file using Reifycs ABF Converter

Start MS-DIAL（Windows GUI）→ File → New project→DIA→setting up configurations

#### Batch Mode

DIA（ABF only）：

```powershell
.\MsdialConsoleApp.exe lcmsdia -i [abf file input] -o [output path] -m [configuration file path]
```

### PFΔScreen

The step after MZmine/MS-DIAL and before in-silico, use CF₂-KMD + Homologs + RT Trends + Diagnostic Fragments + Suspect Lists to first pick out the PFAS-like peaks narrow down the search scope, making subsequent annotations and evidence classification fast and accurate.

Currently can only start via GUI, but the feasibility of automated workflows still remain since it's open source.

Browse Sample.mzML / Blank.mzML→Run FeatureFinding→Run PFASPrioritization

Generate result excel sheet and many interactable HTML images （KMD, m/z–RT, MD/C-m/C , etc）

### GNPS Molecular Networking（FBMN）

Connect MS/MS similar features (peaks) into clusters, spot the same chemical family more easily, Annotations of known objects can be spread to neighbors in the same cluster, which could locate PFAS-like candidates

**input**: MS/MS (MGF) & feature table

**output**: Interactive network view (every node = one feature),  node attribute table(m/z, RT, sample intensity, etc), match result (the match report for the MSP library)

### SIRIUS + CSI:FingerID

Commonly used combination, SIRIUS for molecular formula, CSI:FingerID for structural selection & sorting

**input**: MGF & feature table

SIRIUS → New Project → Import（MGF + Feature table）→ setup configuration → Using MS¹ isotope and MS/MS → compute → Run CSI:FingerID → select dataset(for example, PubChem) → get ranked structure candidates and matching scores

**output**: the best molecular formula, fragment tree, matching score, candidate structure for each feature

### MetFrag

Use MS/MS fragments to perform theoretical fragmentation, fragment and match candidate structures (from databases or local lists) one by one, and rank them according to comprehensive scores such as matching degree for calculation annotation of molecular formulas/structures

MetFrag CLI

First open MetFrag Web, fill in MS/MS, precursor m/z,etc

select data base, run

Fragmentation Settings & Processing → Download Parameters

Download MetFragCommandLine（jar）

```bash
java -jar MetFragCommandLine-X.Y.Z.jar params.txt
```

### CFM-ID 4.0

CFM-ID uses competitive fragmentation modeling to predict/interpret MS/MS fragments, and compare measured spectra with candidate structures one by one to score them for calculation annotations (formulas/structures).

**input**: MS/MS peak table, precursor information, candidate library

**output**: Ranked list of candidate structures, including SMILES/InChI, source library, matching score, matching fragments, etc

### DeePFAS

A deep-learning model that reads MS/MS spectra and outputs a PFAS-likeness probability per feature. It can sort suspects by score and add it to the evidence matrix as AI support. However, it’s probabilistic, not confirmation. Performance depends on CE/polarity/instrument and spectrum quality.

**input**: MS/MS (MGF)

**output**: PFAS_probability score

**CLI**

setting up environment

```bash
git clone https://github.com/CMDM-Lab/DeePFAS.git
cd DeePFAS/DeePFAS
conda create -n DeePFAS python=3.10.0 -y
conda activate DeePFAS
pip install -r requirements.txt
```

download pretrained model(linux)

```bash
./download_models.sh
```

windows manually download

Prepare candidate molecule library, a library already at mol_dataset/mol_database.hdf5, more libraries can be downloaded at HuggingFace

edit configuration file `DeePFAS/config/deepfas_config.json`(which DeePFAS model, mgf and hdf5 file directory)

```json
{
  "msms_path": "data/*.mgf",
  "dataset_path": "mol_dataset/*.hdf5", 
  "output_dir": "runs/output",
  "save_model_path": "DeePFAS/deepfas_saved/deepfas_r2_over_best_model.pt",
  "ae": { "save_model_path": "ae/ae_saved/ae_best_model.pt" },
  "device": "cuda"
}


```

run

```bash
bash ./test_deepfas.sh
```

### FluoroMatch Flow/Modular

Here we use Modular because the workflow has already use MZmine / MS-DIAL for peak detection, alignment, and blank filter, and exported a feature table and MGF. In this scenario, FluoroMatch can using the feature table and MS/MS as input, for PFAS specific annotation and grading.

## Untargeted PFAS LC–HRMS Tools
| Tool                                 | Category                                   | PFAS-Specific                                                   | Inputs / Outputs                                                                                                                                                                                                                                                                                                                                                                                                                                         | Logic                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Strengths & Limitations                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Open Source  | Representative Paper                                    |
| ------------------------------------ | ------------------------------------------ | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |:-------------------------------------------------------:|
| **PFΔScreen**                        | Homologous-series & rule-based PFAS screen | **Yes** (PFAS logic built-in)                                   | It accepts LC HRMS data in profile mode or in mzML format. It then finds features, aligns MS2 data, and produces a prioritized feature list with PFAS evidence scores and annotations.                                                                                                                                                                                                                                                                   | It uses FeatureFinder in OpenMS for peak detection. Then it applies PFAS heuristics. These include CF₂ Kendrick mass defect, KMD analysis, plots of mass defect per carbon against mass to charge per carbon, automatic linking of homologous series, checks of diagnostic fragments and neutral losses, and suspect list matching.                                                                                                                                                                                                                                                                                                                                                                              | It automates multi criterion PFAS detection in a single tool. It combines information from series, fragments, and isotopic patterns. The graphical user interface makes it easier to use.<br/>A key strength is its high effectiveness for known pattern classes. For example, it identified all 15 spiked PFAS in one test.<br/>However, it can miss PFAS that do not show clear fragmentation or belong to a series. These appear as single features. It also needs high resolution data to support isotope and 13C pattern analysis for the best performance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Yes (GitHub) | 2024 (Zweigle *et al.*) DOI: 10.1007/s00216-023-01902-1 |
| **FluoroMatch Flow 2.0 / Modular**   | PFAS-specialized suite                     | **Yes** (PFAS-tailored workflow, PFAS library & rules built-in) | It takes raw vendor files with full scan MS1 and data dependent MS2 spectra, plus at least three blanks. Flow then outputs an annotated feature list. Each feature receives a score from A to E for PFAS likelihood, with proposed identifications and fragment evidence. Modular can also read external peak tables.                                                                                                                                    | It is an end to end PFAS pipeline. It performs peak picking or imports pre picked peaks, then applies blank filtering. Next it matches exact masses against a PFAS database with about 9468 entries. It then runs CF2 Kendrick mass defect filtering and flags features whose mass defect is between minus 0.11 and 0.12. After this it detects homologous series, with at least two members that share the same normalized Kendrick mass defect. It analyzes retention time patterns. It performs class based MS2 fragment screening and checks for 777 known PFAS fragment ions. It also runs in silico MS2 prediction for candidate structures. It combines all evidence into a single confidence score.      | Its main strength is that it is the first complete PFAS non targeted analysis workflow that covers discovery through identification. It greatly increases PFAS detection rates. In one comparison it found about ten times more PFAS from AFFF samples than the earlier version. Its multi tier evidence scoring reduces false positives. In complex AFFF mixtures it filtered out about 96 percent of non PFAS features.<br/>There are also important limitations. It depends on the built in libraries and rules. New PFAS that are not included may be missed or may receive a low score. It also needs tandem MS data on class and fragments to reach high confidence.<br/>It is free to use and comes with a graphical interface and tutorials. However it is not open source and the community cannot modify the code.                                                                                                                                                                                                                    | No           | 2022 (Koelmel *et al.*) DOI: 10.1007/s00216-021-03392-7 |
| **DeePFAS**                          | PFAS-specialized (AI-based annotation)     | **Yes** (trained to recognize PFAS spectral features)           | It takes untargeted tandem MS spectra as input. It can process between one thousand and ten thousand spectra at the same time. For each spectrum it outputs a list of candidate molecules from large databases. The candidates are ranked by similarity. It also assigns an Is PFAS confidence score from 0 to 100 percent that shows how likely the spectrum belongs to a PFAS. Based on a score threshold it labels each spectrum as PFAS or non PFAS. | A deep neural network spectral encoder combines a convolutional neural network and a Transformer model to project MS2 spectra into a learned chemical latent space. During annotation it embeds each unknown spectrum and compares this embedding to a library of embeddings for millions of molecules. The closest matches are returned as candidate molecules. The model then calculates a PFAS confidence score as the percentage of the top candidates that contain PFAS defining substructures CF2 or CF3 groups. This follows the OECD PFAS definition. The method does not use Kendrick mass defect or explicit fragment rules. PFAS recognition instead comes from training on large spectral databases. | Strengths include several key points. AI driven pattern recognition can flag PFAS without predefined rules. It is extremely fast and can screen billions of spectral comparisons in a few seconds. It is more sensitive than rule based filters. For example, in one test DeePFAS flagged 19 of 24 tentatively identified PFAS that lacked clear diagnostic fragments. In the same test PFΔScreen flagged 13.<br/>Limitations are also important. Final structural identifications are only as good as the candidate list. If the true structure is not in PubChem or a similar database, it will not be found. The confidence score of the model can be affected by matrix suppression or unusual fragmentation, which can lower the score. It is mainly a prioritization tool, and the top hits still need validation with expert review or standards.                                                                                                                                                                                        | Yes (GitHub) | 2025 (Wang *et al.*) DOI: 10.1021/acs.est.5c09769       |
| **MZmine (2/3)**                     | Feature picking & alignment                | No (general LC-MS tool, no built-in PFAS logic)                 | It accepts vendor formats and common open formats such as mzML. It outputs MS1 peaks and aligned features. It can also link tandem MS spectra to these features when needed.                                                                                                                                                                                                                                                                             | It supports modular peak detection, deconvolution, isotope grouping, and RANSAC based alignment. It can perform adduct deconvolution and match features to databases. It does not include PFAS specific filters.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | It is a widely used open platform with an intuitive graphical interface, and it is highly flexible. It requires careful parameter tuning for PFAS, otherwise low intensity fluorinated features can be missed. It does not provide automated PFAS recognition.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Yes          | 2010 (Pluskal *et al.*) DOI: 10.1186/1471-2105-11-395   |
| **MS-DIAL 4.x**                      | Feature picking & library search           | No (metabolomics software, PFAS library can be added)           | It reads raw LC HRMS data in mzML and other common formats. It outputs deconvoluted features, aligned peak tables, and tandem MS spectral matches.                                                                                                                                                                                                                                                                                                       | It performs automated centroiding, peak linking, and MS2 deconvolution. It then matches spectra to libraries using spectral similarity. It does not include built in PFAS rules and instead uses PFAS information from the libraries that are provided.                                                                                                                                                                                                                                                                                                                                                                                                                                                          | It is free to use and has a user friendly graphical interface. It is robust for untargeted metabolomics and can handle large datasets. It is not tailored to PFAS and may return thousands of features. It relies on external PFAS libraries for identification.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Yes          | 2015 (Tsugawa *et al.*) DOI: 10.1038/nmeth.3393         |
| **GNPS Molecular Networking** (FBMN) | Molecular networking                       | No (general small-molecule MS/MS)                               | It takes tandem MS spectra as input, for example from MZmine or from mzML data processed through GNPS. It outputs a network graph of spectral nodes, clustered analogs, and library based identifications.                                                                                                                                                                                                                                               | It calculates pairwise MS2 spectral similarities and connects spectra that are above a similarity threshold into networks. Spectra with similar patterns cluster together and this can reveal homologous series and other patterns. Library spectra from GNPS can be used to annotate nodes in the network.                                                                                                                                                                                                                                                                                                                                                                                                      | It reveals groups of structurally related compounds, which is useful for PFAS homologues and analogs. It also integrates community spectral libraries. However there are important limitations. It needs several related PFAS in the dataset to form networks, so it cannot identify isolated unknowns that lack spectral matches or analogs. In addition PFAS spectra in public libraries are still sparse.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Yes          | 2016 (Wang *et al.*) DOI: 10.1038/nbt.3597              |
| **MetFrag**                          | Computed annotation (in silico MS/MS)      | No (general small-molecule)                                     | It takes the accurate mass or molecular formula of an unknown compound and its tandem MS spectrum as input. It then retrieves candidate structures from databases such as PubChem. It outputs a list of candidates ranked by how well their predicted fragments explain the observed spectrum.                                                                                                                                                           | For each candidate structure, it generates plausible fragments by breaking chemical bonds. It then compares the mass to charge ratio values of these predicted fragments to the peaks in the observed tandem MS spectrum. It scores each candidate based on the matched fragment peaks and takes into account mass to charge accuracy, peak intensity, and bond energies. It can also use a limited set of neutral loss rules, such as common rearrangements, to refine the scores. User supplied criteria, such as presence in a suspect list or correlation with retention time, can further improve the ranking.                                                                                              | It is one of the earliest tools that merge spectral matching with structure databases. It is widely used in environmental non targeted analysis.<br/>A key strength is its flexible scoring. Users can add custom rules, for example they can require fluorine atoms in the formula.<br/>However it also has important limitations. It depends on the coverage of the structure databases, and many new PFAS are missing from PubChem and ChemSpider. PFAS often produce similar fragment ions, for example the ion C2F4O with mass to charge ratio 119. As a result MetFrag may not separate isomers well. It also struggles when the molecular formula is unknown or uncertain, because this requires a brute force search across a very large formula space.                                                                                                                                                                                                                                                                                 | Yes          | 2016 (Ruttkies *et al.*) DOI: 10.1186/s13321-016-0115-9 |
| **CFM-ID 4.0**                       | Computed annotation (in silico MS/MS)      | No                                                              | It takes a molecular formula or a list of candidate formulas or structures and a tandem MS spectrum as input. It outputs a ranked list of matching structures or a predicted formula. It assigns a probability based score to each result.                                                                                                                                                                                                               | It uses a probabilistic generative model for fragmentation that is trained on known spectra. For a given structure, CFM ID predicts a theoretical spectrum with peak intensities and compares it to the unknown spectrum, then calculates an entropy based similarity score. It can also perform de novo formula prediction by testing which formulas would most likely produce the observed spectrum through iterative candidate generation and scoring.                                                                                                                                                                                                                                                        | It often performs better than simple rule based scoring for many types of chemicals. This is because it uses the intensity patterns of fragment ions.<br/>One strength is that it can identify likely structures even when there is no exact library match. It can also handle uncommon fragments through its learned model.<br/>There are also several limitations. The training data are mostly biochemicals, so the model may be less accurate for highly fluorinated or polymer like PFAS. It also needs more computing time when the candidate set is very large. If the provided formula is wrong, the results will be off target. It needs at least a correct formula or a list of candidates that is close to the true structure to work well.                                                                                                                                                                                                                                                                                          | Yes          | 2014 (Allen *et al.*) DOI: 10.1021/ac502836x            |
| **SIRIUS + CSI:FingerID**            | Computed annotation (formula & structure)  | No                                                              | It takes high resolution tandem MS data as input and can also use MS1 isotope patterns. The SIRIUS module predicts the molecular formula, and the CSI FingerID module outputs a ranked list of candidate structures with confidence scores.                                                                                                                                                                                                              | SIRIUS uses MS1 isotope fine structure and fragmentation patterns to determine the molecular formula. It scores all candidate formulae that fit the exact mass and compares them to the isotope pattern and plausible fragment tree patterns. CSI FingerID takes the known formula and computes a molecular fingerprint from the tandem MS data. It uses a machine learning model to search large structure databases for the closest matching structures. In simple terms, it predicts which structure is most likely based on the fragmentation fingerprint.                                                                                                                                                   | Its strengths are important. It is very powerful for formula determination and can handle formulas that contain many different heteroatoms, including fluorine. It uses isotope patterns and fragmentation trees to support this. The machine learning search then finds structurally similar candidates even when there is no exact spectral library match. It has achieved top performance in small molecule identification challenges.<br/>There are also clear limitations. The method assumes that the correct formula can be found. Compounds with extremely high fluorine content may be hard to model if the signal is low, and the isotope pattern analysis may fail. The structure ranking in CSI FingerID is limited by the reference database and the training set, so a new PFAS that is not present in these databases may not be suggested. Fingerprint models may also fail to capture unique PFAS fragment behavior, for example frequent neutral loss of HF, which is less common in the metabolomics data used for training. | Yes          | 2015 (Dührkop *et al.*) DOI: 10.1073/pnas.1509788112    |
