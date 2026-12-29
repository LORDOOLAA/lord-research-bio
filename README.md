# lord-research-bio

Fifty-nine agent skills for a wet-lab or computational biology project, on top of the 128-skill research pipeline: sequence and single-cell work, proteomics, flow cytometry, neuroscience data, and the lab automation that produces it.

It is for a bench or computational biologist: a genomics study, a single-cell atlas, a CRISPR screen, a microbiome survey, a proteomics experiment, an electrophysiology dataset. This is the deepest field layer of the eleven areas, and the section below names what it does not reach so the boundary is visible.

The fifty-nine field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-bio
cd lord-research-bio
python3 skills/capability-profile/scripts/profile.py --init        # writes capabilities.yaml
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Sequences and genomes: `biopython`, `pysam`, `scikit-bio`, `bioservices`, `gget`, `primer-design`, `genomic-coordinates`, `polars-bio`, `gtars`, `deeptools`, `tiledbvcf`.
- Bulk and single-cell expression: `bulk-rnaseq`, `pydeseq2`, `anndata`, `scanpy`, `scvi-tools`, `scvelo`, `cellxgene-census`, `arboreto`.
- Screens and enrichment: `mageck`, `pathway-enrichment`, `qiime2-amplicon`, `waypoint-bio`.
- Variants and regulation: `alphagenome`, `genomic-intelligence`, `onekgpd`, `pathogen-variant-surveillance`, `ontology-term-resolution`.
- Proteins and structures: `esm`, `glycoengineering`, `relion`, `adaptyv`. The Tamarind Bio platform is reached through `tamarind`, which is in the chemistry repository.
- Systems biology: `cobrapy`, `tellurium`, `13c-metabolic-flux`, `lamindb`, `primekg`, `ncats-arax`.
- Flow cytometry: `flowio`, `flowkit`.
- Neuroscience: `bids`, `neuropixels-analysis`, `nwb-conversion`, `neurokit2`.
- Pipelines and lab automation: `nextflow`, `pacsomatic`, `dnanexus-integration`, `latchbio-integration`, `benchling-integration`, `labarchive-integration`, `opentrons-integration`, `pylabrobot`, `protocolsio-integration`, `ginkgo-cloud-lab`, `database-lookup`.

## Field skills in this repository (59)

| Skill | What it does |
|---|---|
| `13c-metabolic-flux` | Estimates intracellular metabolic fluxes from steady-state carbon-13 isotope-tracing measurements using validated atom maps, mfapy isotope simulation, constrained multistart fitting, and flux-profile diagnostics. |
| `adaptyv` | Uses the Adaptyv Bio Foundry API and Python SDK to design protein characterization experiments, estimate costs, submit sequences, monitor laboratory progress, and retrieve results. |
| `alphagenome` | Looks up precomputed AlphaGenome effects for a single variant, with the regulatory scores and feature attributions that support them. |
| `anndata` | Handles annotated matrices in single-cell analysis, .h5ad and Zarr files, and integration with the scverse ecosystem. |
| `arboreto` | Infers candidate gene regulatory networks from bulk or single-cell expression data using AertsLab Arboreto GRNBoost2 and GENIE3. |
| `benchling-integration` | Benchling Python SDK and REST API integration for registry entities, inventory, ELN entries, workflows, Benchling Apps, and Data Warehouse queries. |
| `bids` | Organizes, queries, validates, and converts Brain Imaging Data Structure (BIDS) datasets. |
| `biopython` | Provides Biopython workflows for sequence manipulation, file parsing (FASTA/GenBank/PDB), phylogenetics, and programmatic NCBI/PubMed access (Bio.Entrez). |
| `bioservices` | Provides a Python interface to bioinformatics services including UniProt, KEGG, ChEMBL, Reactome, QuickGO, and UniChem. |
| `bulk-rnaseq` | Prepares bulk RNA-seq FASTQ, Salmon, STAR or featureCounts output for gene-level differential expression. |
| `cellxgene-census` | Queries the CZ CELLxGENE Census programmatically for versioned public single-cell and spatial transcriptomics data. |
| `cobrapy` | Runs constraint-based metabolic modelling with COBRApy: flux balance analysis, gene knockouts, flux sampling and growth predictions. |
| `database-lookup` | Queries documented public database APIs with explicit endpoints, filters, pagination, and provenance. |
| `deepspot-m` | Generates transcriptome-wide virtual spatial transcriptomics from H&E histology with DeepSpot-M. |
| `deeptools` | NGS analysis toolkit. BAM to bigWig conversion, QC (correlation, PCA, fingerprints), heatmaps/profiles (TSS, peaks), for ChIP-seq, RNA-seq, ATAC-seq visualization. |
| `dnanexus-integration` | Builds and operates reproducible genomics workloads on DNAnexus with the dx CLI, dxpy, apps/applets, native workflows, dxCompiler, and Nextflow. |
| `esm` | Uses the Biohub esm Python SDK for ESM3 protein generation, ESMC embeddings, and ESMFold2 all-atom folding. |
| `etetoolkit` | Analyzes, manipulates, compares, annotates, and visualizes phylogenetic or other hierarchical trees with ETE 4. |
| `flowio` | Reads, inspects, and writes Flow Cytometry Standard (FCS) 2.0, 3.0, and 3.1 files with FlowIO. |
| `flowkit` | Analyzes flow cytometry data with FlowKit, including spillover compensation, logicle and biexponential transforms, hierarchical gating, GatingML strategies, and supported FlowJo 10 workspaces. |
| `geniml` | Supports audited local Geniml genomic-interval workflows: validate BED and universe contracts, plan Region2Vec or scEmbed runs, inspect model/tokenizer compatibility, and assess consensus universes. |
| `genomic-coordinates` | Converts genomic intervals between coordinate conventions, normalises and compares variant representations, and detects assembly or contig-naming mismatches before they corrupt an analysis. |
| `genomic-intelligence` | Predicts regulatory features, gene structure, and expression directly from DNA sequence using Genomic Intelligence's hosted transformer DNA language models — no local GPU or model weights. |
| `gget` | Queries 20+ bioinformatics resources through CLI/Python. |
| `ginkgo-cloud-lab` | Guides protocol selection, input preparation, pricing checks, and browser ordering on Ginkgo Bioworks Cloud Lab (cloud.ginkgo.bio). |
| `glycoengineering` | Analyzes and engineers protein glycosylation by scanning canonical N-glycosylation sequons, describing S/T-rich regions, checking curated glycan evidence, and preparing NetNGlyc, NetOGlyc and GlycoSHIELD workflows. |
| `gtars` | Supports Gtars for local genomic interval models and set algebra, overlaps and counts, consensus and coverage, tokenization, fragment processing, and refget/BEDbase planning across Python, Rust, and the CLI. |
| `labarchive-integration` | Integrates with the official LabArchives ELN REST-like API and Inventory API v1. |
| `lamindb` | Manages biological datasets and models with LaminDB, including artifact registration, lineage tracking, schema validation, Bionty ontology annotation, query/search, collections, branches, storage, and workflow integrations. |
| `latchbio-integration` | Builds, registers, debugs, and operates bioinformatics workflows on Latch using the Python SDK, CLI, Latch Data and Registry, Nextflow, Snakemake, programmatic execution, and Latch MCP. |
| `mageck` | Analyzes pooled CRISPR screen FASTQ reads and guide-count matrices with MAGeCK, validates guide libraries and contrasts, measures replicate and library QC, and produces gene hit rankings with effect sizes and FDR. |
| `ncats-arax` | Queries the NCATS Translator ARAX production API for bounded, typed, provenance-rich one-hop and endpoint-pinned two-hop biomedical knowledge-graph relationships. |
| `neurokit2` | Builds and audits reproducible NeuroKit2 research workflows for physiological time-series preprocessing, event/interval analysis, multimodal alignment, variability, and complexity. |
| `neuropixels-analysis` | Analyzes Neuropixels extracellular recordings end-to-end with SpikeInterface. |
| `nextflow` | Builds, runs, and debugs Nextflow DSL2 pipelines and nf-core workflows. |
| `nwb-conversion` | Converts neuroscience acquisition data to Neurodata Without Borders files, keeping metadata and clock alignment, and validating the result. |
| `onekgpd` | Queries the 1000 Genomes Project dataset (3,202 whole-genome-sequenced individuals, GRCh38) at the level of individual participants. |
| `ontology-term-resolution` | Resolves free-text scientific labels to ontology term IDs and validates existing CURIEs against the EBI Ontology Lookup Service (OLS4). |
| `opentrons-integration` | Authors, reviews, migrates, simulates, and troubleshoots official Opentrons Python Protocol API v2 protocols for Flex and OT-2 robots. |
| `pacsomatic` | Prepares and launches nf-core/pacsomatic matched tumor-normal PacBio HiFi genomics workflows from unaligned BAM inputs. |
| `pathogen-variant-surveillance` | Queries public GenSpectrum LAPIS data for pathogen genomic surveillance, current lineage nomenclature, weekly sequence proportions, reporting delays, and descriptive mutation frequencies. |
| `pathway-enrichment` | Performs pathway and gene-set enrichment analysis on gene lists or ranked gene data and interprets the results. |
| `phylogenetics` | Builds and analyzes phylogenetic trees using MAFFT multiple sequence alignment, IQ-TREE maximum likelihood with ModelFinder and branch support, and FastTree approximate inference. |
| `polars-bio` | Performs genomic interval overlap, nearest, merge, coverage, complement and subtraction on Polars DataFrames, and reads or writes BED, VCF, BCF, BAM, CRAM, GFF, GTF, FASTA and FASTQ data. |
| `primekg` | Queries a pinned Precision Medicine Knowledge Graph (PrimeKG) CSV for typed gene, drug, disease, and phenotype nodes, direct associations, disease context, and one- or two-hop paths. |
| `primer-design` | Designs and audits PCR and RT-qPCR primers with Primer3, explicit thermodynamic conditions, reference-based off-target amplification searches, and traceable sequence coordinates. |
| `protocolsio-integration` | Reads, validates, and safely exports protocols.io data with current official REST/MCP contracts, or creates non-executing mutation plans. |
| `pydeseq2` | Performs bulk RNA-seq differential expression analysis with PyDESeq2, including count validation, formula designs, explicit contrasts, Wald tests, FDR correction, coefficient-matched LFC shrinkage, and result visualization. |
| `pylabrobot` | Develops and reviews PyLabRobot lab-automation resources, liquid-handling plans, offline simulations, and supported-device integrations. |
| `pysam` | Provides Python/HTSlib workflows for genomic files. |
| `qiime2-amplicon` | Processes paired-end 16S amplicon reads into QIIME 2 ASVs and taxonomy with retained artifact provenance. |
| `relion` | Validates and executes RELION single-particle cryo-EM refinement and half-map postprocessing. |
| `scanpy` | Performs Scanpy single-cell RNA-seq QC, normalization, HVG selection, PCA/UMAP/t-SNE, clustering, exploratory marker ranking, pseudobulk preparation, visualization, and Seurat or SingleCellExperiment RDS conversion to h5ad. |
| `scikit-bio` | Biological data toolkit. Sequence analysis, alignments, phylogenetic trees, diversity metrics (alpha/beta, UniFrac), ordination (PCoA), PERMANOVA, FASTA/Newick I/O, for microbiome analysis. |
| `scvelo` | Performs RNA velocity analysis with scVelo from spliced and unspliced single-cell RNA counts. |
| `scvi-tools` | Fits probabilistic models for single-cell omics, including scVI batch integration, scANVI annotation, totalVI CITE-seq, MultiVI RNA/ATAC integration, and posterior differential expression. |
| `tellurium` | Simulates biochemical kinetic models from SBML or Antimony with Tellurium and libRoadRunner, checks model units, compares deterministic parameter perturbations, and exports and replays SBML plus SED-ML COMBINE archives. |
| `tiledbvcf` | Stores and retrieves genomic variant calls with TileDB-VCF. |
| `waypoint-bio` | Works with Outpost Bio's Waypoint microbiome foundation models, their Atlas corpus and the Compass benchmark. |

## What this repository does not cover

- No clinical decisions, diagnosis or patient-facing work: that is the medicine repo.
- No chemistry synthesis planning, quantum chemistry or materials modelling: that is the chemistry and physics repos.
- No ecology, field biology or climate modelling. The closest this repository gets is microbiome work.
- `database-lookup` covers 80 public databases, but licensed ones (some clinical and patent sources) still need your own access.

It also does not carry the upstream catalogue's cross-field extras: paper-search APIs, poster and slide templates, image generation, market research. The shared pipeline already does those jobs (`literature-research`, `paper-reader`, `latex-posters`, `scientific-slides`, `scientific-visualization`), so they are not duplicated here. The full list of what was left out and why is in `CREDITS.md`.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences, MIT for all 59 field skills here and MIT or Apache-2.0 across the lifecycle layer; each one is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
