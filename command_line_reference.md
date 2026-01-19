# Command Line Reference

Complete reference for all command-line options.

---

## sqanti3_to_UCSC.py

Main tool for converting SQANTI3 outputs to UCSC track hubs.

### Required Arguments

| Argument | Description |
|----------|-------------|
| `--gtf` | SQANTI3 corrected GTF file |
| `--classification` | SQANTI3 classification file |
| `--output` | Output directory for hub files |
| `--genome` | Genome assembly (hg38, mm10, or custom name with --twobit) |

### Common Optional Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--tables` | False | Generate interactive HTML reports (recommended) |
| `--sort-by` | `none` | Sort isoforms by metric (see [options](#sorting-options)) |
| `--no-category-tracks` | False | Skip individual category tracks (faster) |

### Genome Options

| Argument | Description |
|----------|-------------|
| `--chrom-sizes` | Chromosome sizes file (auto-detected for standard genomes) |
| `--twobit` | .2bit file for custom genomes (auto-extracts chrom sizes) |

**Tip:** Use `--twobit` for non-model organisms. See [Custom Genomes](custom_genomes).

### Validation Tracks

Add optional tracks to assess transcript quality:

| Argument | What It Validates | When to Use |
|----------|------------------|-------------|
| `--refGTF` | Shows reference annotation | Always recommended! |
| `--star-sj` | Short-read junction support | You have STAR output |
| `--CAGE_peak` | Transcription start sites (5' ends) | Assess TSS accuracy |
| `--polyA_peak` | Termination sites (3' ends) | Assess TTS accuracy |

**Where to get these files:**
- **refGTF**: Same file used with SQANTI3 ([GENCODE](https://www.gencodegenes.org/), [Ensembl](https://www.ensembl.org/))
- **CAGE/polyA**: See [SQANTI3 CAGE docs](https://github.com/ConesaLab/SQANTI3/wiki/Running-SQANTI3-Quality-Control#incorporating-cage-peak-data---cage_peak) and [polyA docs](https://github.com/ConesaLab/SQANTI3/wiki/Running-SQANTI3-Quality-Control#polya-site-data---polya_peak)

### Debugging Options

| Argument | What It Does |
|----------|--------------|
| `--validate-only` | Check inputs without creating hub (fast) |
| `--dry-run` | Process data but skip bigBed creation |
| `--keep-temp` | Keep temporary files for inspection |
| `--no_highlight` | Disable highlight coloring for top FL isoforms |

### Sorting Options

Control how isoforms are ordered within each genomic position:

| Option | Sorts By | Order |
|--------|----------|-------|
| `none` | No sorting (default) | Arbitrary |
| `FL` | Full-length read count | Most first |
| `iso_exp` | Short read expression for this isoform | Highest first |
| `length` | Transcript length | Longest first |
| `diff_to_TSS` | Distance to reference TSS | Closest first |
| `diff_to_TTS` | Distance to reference TTS | Closest first |
| `dist_to_CAGE_peak` | Distance to CAGE peak | Closest first |
| `dist_to_polyA_site` | Distance to polyA site | Closest first |

**Note:** Sorting affects display order in UCSC but does NOT filter data. See [Isoform Ordering](isoform_ordering).

---

## filter_isoforms.py

Generate standalone HTML reports without creating a track hub.

### Arguments

| Argument | Required | Default | Description |
|----------|----------|---------|-------------|
| `--classification` | Yes | - | SQANTI3 classification file |
| `--output-dir` | Yes | - | Output directory for reports |
| `--include-sequences` | No | False | Include ORF_seq column |

---

## Quick Examples

### Minimal Command

```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output my_hub \
    --genome hg38
```

### Recommended (With Tables)

```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output my_hub \
    --genome hg38 \
    --tables
```

### Full Validation Tracks

```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output my_hub \
    --genome hg38 \
    --refGTF reference.gtf \
    --star-sj SJ.out.tab \
    --CAGE_peak CAGE_peaks.bed \
    --polyA_peak polyA_peaks.bed \
    --tables \
    --sort-by iso_exp
```

### Custom Genome

```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output my_hub \
    --genome my_species_v1 \
    --twobit genome.2bit \
    --tables
```

### Standalone HTML Reports

```bash
python filter_isoforms.py \
    --classification classification.txt \
    --output-dir reports \
    --include-sequences
```

---

## See Also

- **[Quick Reference](quick_reference)** - One-page cheat sheet
- **[Usage Examples](usage_examples)** - More examples with explanations
- **[Custom Genomes](custom_genomes)** - Working with .2bit files
- **[Isoform Ordering](isoform_ordering)** - How sorting works

---
