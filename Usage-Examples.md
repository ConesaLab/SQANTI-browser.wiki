## Basic Usage

Convert SQANTI3 output to a UCSC track hub:

```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38
```

## Upload to UCSC

1. Upload the output directory to a web server (e.g., GitHub)
2. Go to [UCSC Genome Browser](https://genome.ucsc.edu/) → My Data → Track Hubs → Connected Hubs
3. Enter the URL to your publicly available hub.txt file into the URL window
4. Click Add Hub

## With Interactive HTML Tables

Generate both track hub and interactive HTML reports:

```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --tables
```

This creates a `table_reports/` subdirectory with filterable HTML tables for each structural category.

## GitHub Integration (Recommended)

For direct use with UCSC Genome Browser, you can host the output on GitHub.

1. Create a new GitHub repository.
2. Upload the entire output directory to the repository.
3. Get the **Raw URL** of the `hub.txt` file (click "Raw" on the file page).
4. Use this Raw URL in the UCSC Genome Browser "Track Hubs" page.

You do not need to specify any GitHub parameters in the command line, as the hub structure now uses relative paths for portability.

## Custom Chromosome Sizes

### Using a chrom.sizes file:
```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --chrom-sizes /path/to/hg38.chrom.sizes
```

### Using a .2bit file:
```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --twobit /path/to/hg38.2bit
```

## Include STAR Splice Junctions

Add a splice junctions track from STAR output:

```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --star-sj path/to/SJ.out.tab
```

## Simplified Hub (Main Track Only)

Skip category-specific tracks for a simpler hub:

```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --no-category-tracks
```

## Custom Isoform Ordering

Sort isoforms by different metrics:

```bash
# Sort by transcript length (longest first)
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --sort-by length

# Sort by distance to CAGE peak (closest first)
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --sort-by dist_to_CAGE_peak
```

## Validation and Debugging

### Validate inputs only:
```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --validate-only
```

### Dry run (skip bigBed/hub creation):
```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --dry-run
```

### Keep temporary files:
```bash
python sqanti3_to_UCSC.py \
    --gtf your_corrected.gtf \
    --classification your_classification.txt \
    --output my_hub \
    --genome hg38 \
    --keep-temp
```

## Standalone HTML Reports

Generate HTML reports without the track hub:

```bash
python filter_isoforms.py \
    --classification your_classification.txt \
    --output-dir reports
```

### Include ORF sequences:
```bash
python filter_isoforms.py \
    --classification your_classification.txt \
    --output-dir reports \
    --include-sequences
```

