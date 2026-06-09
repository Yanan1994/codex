# QC Checklist

## Input QC

- Record file names, dimensions, delimiter, encoding, and header interpretation.
- Check duplicated sample IDs and duplicated feature IDs.
- Check missing values in expression and metadata.
- Confirm expression matrix orientation.
- Confirm expression unit and whether log transformation has already occurred.
- Inspect sample ID overlap between expression and metadata.

## Feature QC

- Remove empty feature IDs.
- Remove control probes/features when clearly annotated.
- Remove all-zero rows for count matrices.
- Remove zero-variance rows when appropriate for correlation, clustering, PCA, or modeling.
- Collapse duplicated genes only with a declared rule.

## Sample QC

- Align expression columns to metadata rows.
- Report samples present only in expression.
- Report samples present only in metadata.
- Check group sizes after matching.
- Check batch distribution by group if batch information exists.

## Clinical QC

- Verify survival status coding.
- Verify survival time is positive and in the intended unit.
- Check impossible ages, dates, or categorical encodings.
- Make reference levels explicit for categorical variables.

## Recommended Output Names

- `expression_clean_<unit>.tsv`
- `metadata_matched.tsv`
- `group_table.tsv`
- `sample_overlap_report.tsv`
- `feature_mapping_report.tsv`
- `qc_summary.tsv`
- `wrangling_log.md`

## Minimum QC Summary Fields

- Original expression dimensions.
- Cleaned expression dimensions.
- Original metadata rows.
- Matched metadata rows.
- Number of dropped samples.
- Number of dropped features.
- Duplicate handling rule.
- ID mapping source.
- Expression unit.
- Notes for downstream analysis.
