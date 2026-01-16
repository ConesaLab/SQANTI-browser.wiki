## sqanti3_to_UCSC.py

Main conversion tool for creating UCSC track hubs.

### Required Arguments

| Argument | Description |
|----------|-------------|
| `--gtf` | Path to SQANTI3 corrected GTF file |
| `--classification` | Path to SQANTI3 classification file |
| `--output` | Output directory for generated files |
| `--genome` | Genome assembly name (e.g., hg38, mm10, dm6, or a custom name if using --twobit) |

### Optional Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--chrom-sizes` | - | Path to chromosome sizes file |
| `--twobit` | - | Path to genome .2bit file. Use this for custom genomes. See [Working with Custom Genomes](Custom-Genomes) |
| `--star-sj` | - | Path to STAR `SJ.out.tab` for splice junctions track |
| `--CAGE_peak` | - | Path to CAGE peak BED file for TSS validation. See [Validation Tracks](#validation-tracks) below |
| `--polyA_peak` | - | Path to PolyA peak BED file for TTS validation. See [Validation Tracks](#validation-tracks) below |
| `--refGTF` | - | Path to reference GTF file for direct comparison with SQANTI3 transcripts |
| `--tables` | False | Generate interactive HTML tables for each category |
| `--sort-by` | `none` | Sort isoforms by metric (see below) |
| `--no-category-tracks` | False | Only generate the main track |
| `--keep-temp` | False | Keep temporary files for debugging |
| `--validate-only` | False | Validate inputs and exit |
| `--dry-run` | False | Process up to BED file, skip bigBed/hub |

### Validation Tracks

SQANTI-browser supports optional validation data tracks that can help assess the quality of transcript start and end sites:

#### CAGE Peak Data (`--CAGE_peak`)

**CAGE (Cap Analysis of Gene Expression)** peaks represent transcription start sites (TSS) detected from short-read data. These can be used to validate the 5' ends of your long-read transcripts.

**How to obtain CAGE peak files:**
- If you provided CAGE peak data when running SQANTI3 (via `--CAGE_peak`), you can use the same file here
- For information on where to obtain CAGE peak data and how to format it, see the [SQANTI3 documentation on CAGE peaks](https://github.com/ConesaLab/SQANTI3/wiki/Running-SQANTI3-Quality-Control#incorporating-cage-peak-data---cage_peak)

**File format:** BED format (tab-delimited) with at least 6 columns: `chr`, `start`, `end`, `name`, `score`, `strand`

#### PolyA Peak Data (`--polyA_peak`)

**PolyA site peaks** represent polyadenylation sites detected from short-read data. These can be used to validate the 3' ends (transcription termination sites) of your long-read transcripts.

**How to obtain PolyA peak files:**
- If you provided polyA peak data when running SQANTI3 (via `--polyA_peak`), you can use the same file here
- For information on where to obtain polyA site atlases and how to format them, see the [SQANTI3 documentation on polyA data](https://github.com/ConesaLab/SQANTI3/wiki/Running-SQANTI3-Quality-Control#polya-site-data---polya_peak)

**File format:** BED format (tab-delimited) with at least 6 columns: `chr`, `start`, `end`, `name`, `score`, `strand`. Additional columns are supported.

#### Reference Annotation (`--refGTF`)

**Reference genome annotation** displays the reference transcripts used for SQANTI3 analysis. This allows direct visual comparison between your SQANTI3-annotated isoforms and the reference annotation.

**How to obtain reference GTF files:**
- Use the same reference GTF file that you provided to SQANTI3 for the initial analysis
- For the example dataset (chr22), you can obtain the reference from: [SQANTI3 repository](https://github.com/ConesaLab/SQANTI3/blob/master/data/reference/gencode.v38.basic_chr22.gtf)
- For full genome annotations, download from [GENCODE](https://www.gencodegenes.org/), [Ensembl](https://www.ensembl.org/), or [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/)

**File format:** GTF format (standard gene annotation format)

**Note:** SQANTI-browser will automatically filter these validation tracks to match the chromosomes and coordinate ranges present in your transcriptome data.

### Sort-by Options

| Option | Description | Order |
|--------|-------------|-------|
| `none` (default) | No secondary sorting | No sorting |
| `iso_exp` | Isoform expression | Highest first |
| `length` | Transcript length | Longest first |
| `FL` | Full-length reads | Highest first |
| `diff_to_TSS` | Distance to reference TSS | Closest first |
| `diff_to_TTS` | Distance to reference TTS | Closest first |
| `diff_to_gene_TSS` | Distance to gene TSS | Closest first |
| `diff_to_gene_TTS` | Distance to gene TTS | Closest first |
| `dist_to_CAGE_peak` | Distance to CAGE peak | Closest first |
| `dist_to_polyA_site` | Distance to polyA site | Closest first |

---

## filter_isoforms.py

Standalone tool for generating interactive HTML reports.

### Required Arguments

| Argument | Description |
|----------|-------------|
| `--classification` | Path to SQANTI3 classification file |
| `--output-dir` | Output directory for HTML reports |

### Optional Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--include-sequences` | False | Include ORF_seq column (excluded by default) |

---

## Examples

### Basic conversion:
```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output hub \
    --genome hg38
```

### Full-featured conversion:
```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output hub \
    --genome hg38 \
    --tables \
    --sort-by iso_exp \
    --star-sj SJ.out.tab \
    --CAGE_peak human.refTSS.bed \
    --polyA_peak polyApeaks.atlas.bed \
    --refGTF gencode.v38.annotation.gtf
```

### Standalone HTML reports:
```bash
python filter_isoforms.py \
    --classification classification.txt \
    --output-dir reports
```
