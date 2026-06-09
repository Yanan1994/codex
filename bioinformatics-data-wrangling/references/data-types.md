# Bioinformatics Data Types

## Expression Matrices

Common orientations:

- Genes/probes/features in rows and samples in columns. This is the default target orientation.
- Samples in rows and genes in columns. Transpose only after confirming sample IDs and feature IDs.

Common units:

- Raw counts: non-negative integers, required by DESeq2/edgeR-style count models.
- TPM/FPKM/RPKM: normalized continuous expression, often used for visualization, correlation, clustering, and some modeling workflows.
- Log2 expression: continuous values that may contain decimals and small ranges. Confirm whether an offset was used.

## GEO Patterns

GEO datasets often include:

- Series matrix files with expression and sample annotations.
- Platform annotation files mapping probe IDs to gene symbols.
- Supplemental files with processed matrices or raw counts.

Checks:

- Confirm whether rows are probes or genes.
- Split multi-gene probe annotations carefully.
- Remove control probes and blank gene symbols.
- If multiple probes map to the same gene, document the collapse rule.

## TCGA Patterns

TCGA workflows often require:

- Sample barcode parsing.
- Tumor-normal filtering.
- Patient-level clinical endpoint alignment.
- De-duplication when multiple aliquots or samples map to one patient.

Useful barcode levels:

- 12 characters: patient.
- 15 or 16 characters: sample type level, depending on delimiter handling.
- Full barcode: aliquot/file-level specificity.

Always state which barcode level is used.

## Clinical Metadata

Required checks:

- Unique sample or patient key.
- Group variable coding and reference level.
- Survival time unit and censoring code.
- Missingness by key endpoint and covariates.
- Numeric columns accidentally imported as text.

Keep original clinical fields when recoding, and create new clean variables rather than overwriting ambiguous source columns.

## ID Mapping

Common mappings:

- Ensembl ID to gene symbol.
- Probe ID to gene symbol.
- Gene symbol cleanup after version suffix removal.

Rules:

- Remove Ensembl version suffix only when the annotation source expects bare Ensembl IDs.
- Preserve unmapped IDs in a report.
- Do not silently discard many-to-many mappings.
