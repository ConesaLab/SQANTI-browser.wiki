# Output Files

---

## Expected File Sizes

| File Type | Typical Size | Notes |
|-----------|-------------|-------|
| `.bb` (bigBed) | 10-50% of GTF | Compressed binary format |
| `.html` (docs) | 5-20KB each | Small documentation files |
| `trix.ix/ixx` | 1-5% of classification | Search index |
| **Total hub** | ~50% of input files | Approximate |

**Example:** GTF (100MB) + Classification (50MB) → Hub (~75MB)

---

## Directory Structure

```
output_directory/
├── hub.txt                              # Main hub configuration
├── genomes.txt                          # Genome assembly mapping
├── README.md                            # Hub documentation
└── {genome}/                            # Genome-specific directory
    ├── trackDb.txt                      # Track configuration
    ├── groups.txt                       # Track groups
    ├── trix.ix                          # Trix search index
    ├── trix.ixx                         # Trix search index
    ├── {genome}_sqanti3.bb              # Main bigBed with all transcripts
    ├── {genome}_sqanti3_full-splice_match.bb      # Category-specific bigBed
    ├── {genome}_sqanti3_incomplete-splice_match.bb
    ├── {genome}_sqanti3_novel_in_catalog.bb
    ├── {genome}_sqanti3_novel_not_in_catalog.bb
    ├── {genome}_sqanti3_genic.bb
    ├── {genome}_sqanti3_antisense.bb
    ├── {genome}_sqanti3_fusion.bb
    ├── {genome}_sqanti3_intergenic.bb
    ├── {genome}_sqanti3_genic_intron.bb
    ├── {genome}_sqanti3_track.html      # Main track documentation
    ├── {genome}_sqanti3_*.html          # Category track documentation
    ├── {genome}_star_sj.bb              # STAR junctions (optional)
    ├── {genome}_star_sj_track.html      # STAR track documentation (optional)
    ├── {genome}_cage_peaks.bb           # CAGE peaks (optional)
    ├── {genome}_cage_peaks_track.html   # CAGE track documentation (optional)
    ├── {genome}_polya_peaks.bb          # PolyA peaks (optional)
    ├── {genome}_polya_peaks_track.html  # PolyA track documentation (optional)
    ├── {genome}_reference.bb            # Reference annotation (optional)
    └── {genome}_reference_track.html    # Reference track documentation (optional)
```

## File Descriptions

### Hub Configuration Files

| File | Description |
|------|-------------|
| `hub.txt` | Main hub entry point - contains hub name, email, and references |
| `genomes.txt` | Maps genome assembly to trackDb location (and defines custom genome if 2bit used) |
| `{genome}/trackDb.txt` | Defines all tracks, filters, and display settings |
| `{genome}/groups.txt` | Defines track groups for organization |

### BigBed Files (in genome subdirectory)

| File | Description |
|------|-------------|
| `{genome}_sqanti3.bb` | All transcripts colored by structural category |
| `{genome}_sqanti3_{category}.bb` | Transcripts of a single category |
| `{genome}_star_sj.bb` | STAR splice junctions (if `--star-sj` used) |
| `{genome}_cage_peaks.bb` | CAGE peaks for TSS validation (if `--CAGE-peak` used) |
| `{genome}_polya_peaks.bb` | PolyA peaks for TTS validation (if `--polyA-peak` used) |
| `{genome}_reference.bb` | Reference genome annotation (if `--refGTF` used) |

### Trix Index Files (in genome subdirectory)

| File | Description |
|------|-------------|
| `trix.ix` | Main search index |
| `trix.ixx` | Secondary index for efficient lookups |

### Documentation Files

| File | Description |
|------|-------------|
| `README.md` | Hub usage instructions |
| `{genome}/{genome}_sqanti3_track.html` | Filter documentation for main track |
| `{genome}/{genome}_sqanti3_{category}.html` | Filter documentation for category tracks |
| `{genome}/{genome}_star_sj_track.html` | Documentation for STAR junctions track (if used) |
| `{genome}/{genome}_cage_peaks_track.html` | Documentation for CAGE peaks track (if used) |
| `{genome}/{genome}_polya_peaks_track.html` | Documentation for PolyA peaks track (if used) |
| `{genome}/{genome}_reference_track.html` | Documentation for reference annotation track (if used) |
| `{genome}/{genome}_description.html` | Description page for user-defined genome (only if --twobit used) |

### HTML Reports (with --tables)

| File | Description |
|------|-------------|
| `{category}_isoforms.html` | Interactive table with all columns, filters, and export |

## BigBed Format

The bigBed files use BED12+N format where N is the number of extra columns from the classification file.

### Standard BED12 Columns

| Column | Description |
|--------|-------------|
| chrom | Chromosome |
| chromStart | Start position |
| chromEnd | End position |
| name | Isoform ID |
| score | Score (0-1000) |
| strand | + or - |
| thickStart | CDS start |
| thickEnd | CDS end |
| itemRgb | Color (RGB) |
| blockCount | Number of exons |
| blockSizes | Exon sizes |
| chromStarts | Exon starts |

### Extra Columns

All columns from the classification file are included, such as:
- `structural_category`
- `associated_gene`
- `associated_transcript`
- `coding`
- `iso_exp`
- `FL`
- And many more...
  
**For explanation of all columns, please refer to [SQANTI3 wiki](https://github.com/ConesaLab/SQANTI3/wiki/Understanding-the-output-of-SQANTI3-QC#glossary-of-classification-file-columns-classificationtxt)**

---

## See Also

- **[Quick Reference](quick_reference)** - Command cheat sheet
- **[Command Line Reference](command_line_reference)** - All options explained
- **[Troubleshooting](troubleshooting)** - Common issues

---
