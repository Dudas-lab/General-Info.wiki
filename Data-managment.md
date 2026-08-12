# Data managment
## *GOLDEN RULE: DON'T DELETE FILES BEFORE PUBLICATION*

## Data hierchy 

```
Project_ID/
├── README.md
├── metadata/
├── primary_input_data/
├── participant_01/
│   ├── input/
│   ├── output/
│   ├── logs/
│   ├── scripts/
│   └── temp/
├── participant_02/
│   ├── input/
│   ├── output/
│   ├── logs/
│   ├── scripts/
│   └── temp/
└── shared_results/
```
| Location | What to keep there | Purpose / rules |
|---|---|---|
| `README.md` | Project description, contacts, folder structure, data sources, workflow overview, key commands, and useful links | Main entry point for anyone working on the project |
| `metadata/` | Sample manifest, sample metadata, data dictionary, sequencing-run details, project design, reference/database versions | Central documentation source. Avoid uncontrolled duplicate metadata in individual folders |
| `primary_input_data/` | Original files received from sequencing facilities, collaborators, instruments, or public repositories | **Read-only** source copy. Never modify, overwrite, or manually edit files here |
| `participant_XX/input/` | Input files needed for one person’s analysis, configuration files, and preferably symlinks to large raw-data files | Keeps analyses separated. Avoid copying large primary data when a symlink can be used |
| `participant_XX/output/` | Meaningful generated outputs: cleaned reads, assemblies, annotations, variant calls, tables, figures, and reports | Use descriptive names. Keep only outputs needed for reuse, reporting, or reproducibility |
| `participant_XX/logs/` | Slurm job logs, workflow logs, QC reports, tool-version records, executed commands | Supports troubleshooting, auditing, and reproducibility |
| `participant_XX/temp/` | Temporary files, software caches, scratch files, and regenerable intermediate outputs | Not intended for long-term storage or backup. Remove regularly after checking outputs |
| `shared_results/` | Reviewed, combined project-wide results: final figures, merged tables, presentation files, and manuscript-ready outputs | Store only agreed, stable outputs—not personal analyses or unreviewed drafts |


## Data types

| Data category | Contents | Source | Canonical storage location |
|---|---|---|---:|
| Sample metadata | Sample ID, Accesion, location, organism, time, taxonomy id | Laboratory / external| [Path or repository] |
| Raw sequencing data | Files and sequencing info in README | Sequencing provider / instrument | [Path or archive] |
| Intermediate files | Pipeline info, initial files,  | Analysis pipeline | [Path] |
| Final results | Pipeline info, descriptions, data used | Analysis pipeline | [Path/repository] |
| Code and workflows | version, expected inputs/outputs, env description | Lab | [Git repository] |
| Containers / environments | Publication id, usage cases, codes and workflows it is used in | Lab | [Registry/repository] |


## Data storage 

## Long-term vs short-term storage

### Long-term storage

Store files that are original, final, difficult to recreate, or required for reproducibility.

- **OneCloud** — for smaller files:
  - Project `README.md` files and documentation
  - Sample metadata, sample sheets, and data dictionaries
  - Protocols, project plans, and meeting notes
  - Final reports, tables, presentations, and manuscript files
  - Important configuration and parameter files
  - Final QC summaries and selected analysis logs

- **GitHub** — for version-controlled project materials:
  - Analysis scripts in R, Python, Bash, etc.
  - Snakemake, Nextflow, or other workflow files
  - Configuration files and parameter files
  - Conda environment YAML files, `renv.lock`, `requirements.txt`, and container definitions
  - Documentation and Markdown files
  - Small figures used in documentation or publications
  - Do **not** upload raw sequencing data, large intermediate files, sensitive data, or passwords/API keys

- **External hard drive** — for large files:
  - Original raw sequencing data, such as `FASTQ.gz`
  - Large final processed datasets
  - Genome assemblies and annotations
  - Alignment files, such as `BAM`, `CRAM`, and their indexes
  - Variant files, such as compressed `VCF.gz` and indexes
  - Large reference genomes and databases
  - Large final figures or supplementary files
  - Include a `README.md` and `checksums.sha256` file with every archived dataset
  - Keep at least one additional copy of irreplaceable raw data where possible

### Short-term storage

Store files that are actively being used, can be regenerated, or do not need permanent backup.

- **HPC project storage / active project directory**:
  - Input data currently being analysed
  - Active pipeline outputs
  - Current reference databases
  - Temporary analysis results
  - Files being prepared for transfer, QC, or archiving
  - Do not treat working storage as the only copy of important data

- **`participant_XX/temp/`**:
  - Temporary workflow directories
  - Decompressed copies of compressed files
  - Tool and container caches
  - Scratch files and partial outputs
  - Intermediate files that can be recreated from saved input data and code
  - Delete after confirming that the final outputs are complete and archived

- **`participant_XX/logs/`**:
  - Slurm job logs
  - Pipeline logs and error logs
  - Command output
  - QC logs
  - Keep during active analysis
  - Archive only logs needed to document, troubleshoot, or reproduce final results

- **Do not retain long-term**:
  - Failed analysis attempts
  - Duplicate downloads
  - Superseded intermediate results
  - Large caches
  - Uncompressed duplicates of archived compressed data
  - Temporary alignment/sorting files that can be recreated

## Naming convention

Use descriptive, machine-readable names. Avoid spaces, ambiguous dates, and terms such as `final`, `final2`, or `new`.

```text
[project]_[sample-or-cohort]_[data-type]_[method-or-version]_[YYYYMMDD].[ext]
```

**Examples**

```text
ACHRO_2026_S012_illumina_R1.fastq.gz
ACHRO_2026_all-isolates_variants_snippy-v4.6.0.vcf.gz
ACHRO_2026_gwas_pyseer-kmers_v1.2.tsv
ACHRO_2026_qc-summary_20260812.html
```
