
Access filters by right-clicking on a track and selecting "Configure" or through the track settings page.

## Dropdown Filters

Most categorical columns use dropdown menus for easy selection:

| Filter | Description | Values |
|--------|-------------|--------|
| structural_category | Structural category | FSM, ISM, NIC, NNC, genic, antisense, fusion, intergenic, genic_intron |
| subcategory | Subcategory | mono-exon, multi-exon, 3prime_fragment, 5prime_fragment, etc. |
| coding | Coding status | coding, non_coding |
| FSM_class | FSM classification | A, B, C, D |
| all_canonical | Canonical splice sites | canonical, non_canonical |
| RTS_stage | RTS stage | True, False |
| bite | BITE status | True, False |
| predicted_NMD | NMD prediction | True, False |
| within_CAGE_peak | Within CAGE peak | True, False |
| polyA_motif_found | PolyA motif found | True, False |

## Text Filters (Wildcard)

Use `*` as wildcard for flexible matching on columns with many unique values:

| Filter | Description | Example |
|--------|-------------|---------|
| associated_gene | Gene name | `BRCA1`, `ENSG*` |
| associated_transcript | Reference transcript | `ENST00000357654*`, `novel` |
| min_cov_pos | Minimum coverage position | `junction_1`, `junction*` |

## Numeric Range Filters

Set minimum and maximum values using sliders:

| Filter | Description | Typical Range |
|--------|-------------|---------------|
| length | Transcript length (bp) | 0 - 100,000 |
| exons | Number of exons | 0 - 200 |
| iso_exp | Isoform expression (TPM) | 0 - 100,000 |
| gene_exp | Gene expression (TPM) | 0 - 100,000 |
| ratio_exp | Expression ratio | 0 - 1 |
| FL | Full-length read count | 0 - 100,000 |
| min_cov | Minimum junction coverage | 0 - 10,000 |
| ORF_length | ORF length (aa) | 0 - 50,000 |
| CDS_length | CDS length (bp) | 0 - 50,000 |
| diff_to_TSS | Distance to reference TSS | -100,000 - 100,000 |
| diff_to_TTS | Distance to reference TTS | -100,000 - 100,000 |
| dist_to_CAGE_peak | Distance to CAGE peak | -10,000 - 10,000 |
| dist_to_polyA_site | Distance to polyA site | -10,000 - 10,000 |

## Density visualization

Select density visualization to summarize the tracks based on prevalence of regions. Useful to help understand prevalence of exons or diversity of Transcription Start Sites (TSS) and Transcription Termination Sites (TTS)
.
## How to Apply Filters

1. **Right-click** on the track in the genome browser
2. Select **"Configure"** or **"Filter"**
3. You'll see:
   - **Sliders** for numeric ranges
   - **Text boxes** for gene/transcript search
   - **Dropdown menus** for categorical filters
4. Set your desired filters
5. Click **"Submit"** to apply

## Tips

- Use the main SQANTI3 track to see all isoforms colored by category
- Use category-specific tracks to focus on a single structural category
- Combine multiple filters to narrow down your search
- Check the track HTML documentation for available values in each filter

