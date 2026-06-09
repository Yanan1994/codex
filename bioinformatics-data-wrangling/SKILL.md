---
name: bioinformatics-data-wrangling
description: Use when organizing, cleaning, validating, or preparing bioinformatics analysis data. This skill covers RNA-seq expression matrix wrangling, TPM/FPKM/counts cleaning, sample-name and clinical metadata matching, probe/gene symbol/Ensembl ID handling, GEO/TCGA data organization, pre-differential-analysis checks, missing values, duplicate genes, batch information, and standardized analysis-ready input files for downstream bioinformatics and statistical analysis.
---

# Bioinformatics Data Wrangling

Use this skill to turn messy bioinformatics inputs into reproducible, analysis-ready tables.

## Capabilities

- RNA-seq expression matrix organization.
- TPM, FPKM, and raw counts data cleaning.
- Sample-name matching between expression data, clinical metadata, and group tables.
- Probe ID, gene symbol, and Ensembl ID processing.
- GEO and TCGA dataset organization.
- Pre-differential-expression-analysis checks.
- Missing value, duplicate gene, and batch information handling.
- Standardized output files for downstream analysis.

## Core Workflow

1. Identify the analysis target: differential expression, survival, diagnostic model, immune infiltration, WGCNA, pathway analysis, multi-omics integration, or figure-ready summaries.
2. Inventory all inputs: expression matrix, count matrix, phenotype/clinical table, sample annotation, platform/probe annotation, batch table, gene mapping table, and any grouping file.
3. Determine data scale and format before editing: rows as genes/probes/features, columns as samples, ID type, expression unit, missingness, duplicated features, duplicated samples, and sample-name conventions.
4. Normalize names and keys early: trim whitespace, standardize case only when safe, keep original IDs in backup columns, and document every mapping rule.
5. Align sample sets explicitly: intersect expression columns and metadata samples, report dropped samples, and keep metadata ordered to match the expression matrix.
6. Handle feature IDs deliberately: convert probes/Ensembl IDs/gene symbols with a trusted annotation source, preserve mapping provenance, and resolve duplicates using a declared rule.
7. Validate biological and statistical assumptions: group sizes, missing clinical endpoints, impossible survival times, batch imbalance, zero-variance genes, all-zero count rows, and extreme outliers.
8. Save clean outputs with clear names and machine-readable logs: cleaned expression, matched metadata, group table, dropped sample list, ID mapping summary, and QC summary.

## Default Deliverables

For most data-cleaning tasks, produce:

- A cleaned expression matrix with features in rows and samples in columns.
- A matched metadata table ordered exactly like expression columns.
- A compact QC report describing dimensions, dropped rows/columns, duplicate handling, missing values, and ID conversion.
- Reproducible R or Python code, preferably as a script or notebook depending on the user's workflow.

## Decision Rules

- Ask before choosing a duplicate-gene rule if it changes biological interpretation. Otherwise default to keeping the row with the largest mean expression after documenting it.
- Do not log-transform count data unless the downstream method requires it. Keep raw counts for DESeq2/edgeR-style workflows.
- Do not mix TPM/FPKM/counts as if they were equivalent. Label units in filenames and reports.
- Preserve sample IDs exactly unless a mapping table proves the intended transformation.
- For TCGA barcodes, use the portion needed for the task and state the level used, such as patient-level 12-character IDs or sample-level 16-character IDs.
- For survival data, require status coding, time unit, and censoring definition before modeling.

## Reference Files

Load only the relevant reference when needed:

- `references/data-types.md`: GEO, TCGA, RNA-seq matrix, count/TPM/FPKM, clinical metadata, probe annotation, and common file-format patterns.
- `references/qc-checklist.md`: Practical QC checklist and output naming conventions.

## Implementation Guidance

Use structured readers and data-frame operations instead of ad hoc string parsing. Prefer R with `readr`, `data.table`, `dplyr`, `tidyr`, and Bioconductor annotation packages when the user is in an R workflow. Prefer Python with `pandas`, `numpy`, and `anndata`/`scanpy` only when the user asks for Python or single-cell-style structures.

When writing scripts, make file paths configurable at the top, keep transformation steps in readable blocks, and write intermediate QC tables so the user can audit what changed.
