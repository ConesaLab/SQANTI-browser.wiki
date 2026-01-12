
Control how isoforms are ordered in the UCSC Genome Browser visualization.

## Sorting Strategy

The sorting strategy has three levels:

1. **Primary: Genomic position** (chromosome and start position)
   - *Required by bigBed format - cannot be changed*

2. **Secondary: Reference transcript** (`associated_transcript`)
   - Groups isoforms mapping to the same reference together

3. **Tertiary: Your chosen metric** (default: `iso_exp`)
   - Sorts isoforms within each group

## Available Sorting Options

| Option | Description | Order |
|--------|-------------|-------|
| `none` (default) | No sorting | No sorting |
| `iso_exp` | Isoform expression | Highest first |
| `length` | Transcript length | Longest first |
| `FL` | Full-length reads | Highest first |
| `diff_to_TSS` | Distance to reference TSS | Closest first |
| `diff_to_TTS` | Distance to reference TTS | Closest first |
| `diff_to_gene_TSS` | Distance to gene TSS | Closest first |
| `diff_to_gene_TTS` | Distance to gene TTS | Closest first |
| `dist_to_CAGE_peak` | Distance to CAGE peak | Closest first |
| `dist_to_polyA_site` | Distance to polyA site | Closest first |

## Usage

```bash
# Sort by expression (default)
python sqanti3_to_UCSC.py ... --sort-by iso_exp

# Sort by transcript length
python sqanti3_to_UCSC.py ... --sort-by length

# Sort by distance to CAGE peak
python sqanti3_to_UCSC.py ... --sort-by dist_to_CAGE_peak
```

## Understanding the Limitation

**⚠️WARNING:** The bigBed format **requires** files to be sorted by genomic position (chromosome, then start coordinate). This means:

✅ **Within the same start position**: Isoforms are sorted by your chosen metric

✅ **Same reference transcript at same position**: Grouped together and sorted by metric

❌ **Different start positions**: Cannot be globally reordered

### Example

For gene X with isoforms at positions 1000 and 1050:

1. Isoforms at position 1000 appear first (sorted by expression within that group)
2. Isoforms at position 1050 appear next (sorted by expression within that group)
3. The highest-expressed isoform overall might not appear first if it starts at position 1050

This is a fundamental requirement of the UCSC Genome Browser's bigBed format.

## Handling NA Values

If the specified column contains NA values:

1. A warning is printed to the console
2. NA values are sorted last within each group
3. If all values are NA, the tool falls back to `iso_exp`
4. If `iso_exp` is also all NA, arbitrary ordering is used

