# Glossary

Common terms used in SQANTI-browser documentation.  
Further information on SQANTI3 Quality Control features: [SQANTI3 wiki](https://github.com/ConesaLab/SQANTI3/wiki/Understanding-the-output-of-SQANTI3-QC#glossary-of-classification-file-columns-classificationtxt)

---

## A

**Associated Gene**
: The reference gene that a transcript overlaps or is nearest to.

**Associated Transcript**
: The reference transcript that best matches the isoform structure.

**AutoSQL**
: A schema definition format used by UCSC to describe custom fields in bigBed files.

## B

**BED (Browser Extensible Data)**
: A tab-delimited text format for genomic coordinates. BED12 includes exon/intron structure.

**bigBed**
: Compressed, indexed binary format for BED files. Required by UCSC Genome Browser for large datasets.

**BITE (Biologically Interesting Transcript Entities)**
: SQANTI3 classification for transcripts with unusual features.

## C

**CAGE (Cap Analysis of Gene Expression)**
: Method for detecting transcription start sites using 5' cap capture.

**Chrom.sizes**
: File listing chromosome names and their lengths, required for bigBed conversion.

**Classification File**
: SQANTI3 output file (`*_classification.txt`) containing quality metrics and categories for each isoform.

**CDS (Coding Sequence)**
: The portion of an mRNA that is translated into protein.

## F

**FSM (Full Splice Match)**
: Isoform with exact match to a reference transcript (all junctions identical).

**Full-Length (FL) Reads**
: Long reads spanning the entire transcript from TSS to TTS.

## G

**GenePred**
: UCSC format for gene predictions, intermediate format between GTF and BED.

**Genome Assembly**
: A reference sequence representing a species' genome (e.g., hg38, mm10).

**GTF (Gene Transfer Format)**
: Tab-delimited text format for gene annotations, includes exon coordinates and metadata.

## H

**Hub (Track Hub)**
: Self-contained set of files describing custom tracks for UCSC Genome Browser.

**hub.txt**
: Main configuration file for a UCSC track hub.

## I

**ISM (Incomplete Splice Match)**
: Isoform matching a subset of reference transcript junctions (missing some exons).

**Isoform**
: Alternative transcript variant from the same gene, with different exon usage.

## J

**Junction**
: Splice site where two exons are joined (intron removed).

## N

**NIC (Novel In Catalog)**
: Isoform with novel combination of known junctions.

**NMD (Nonsense-Mediated Decay)**
: Quality control mechanism that degrades mRNAs with premature stop codons.

**NNC (Novel Not in Catalog)**
: Isoform containing at least one novel junction not in the reference.

## O

**ORF (Open Reading Frame)**
: Continuous sequence of codons between start and stop codons.

## P

**PolyA Site**
: Location where poly(A) tail is added during mRNA processing (3' end).

## R

**Reference Transcript**
: Annotated transcript from a reference database (e.g., GENCODE, RefSeq).

**RTS (RT-Switching)**
: Artifact where reverse transcriptase switches templates mid-read.

## S

**SQANTI3**
: Quality control tool for long-read transcriptomes (predecessor to SQANTI-browser).

**SQANTI-reads**
: Extension of SQANTI3 for multi-sample quality assessment.

**Structural Category**
: SQANTI3 classification of isoform type (FSM, ISM, NIC, NNC, genic, antisense, fusion, intergenic, genic_intron).

## T

**Track**
: Visual representation of genomic data in a genome browser.

**trackDb.txt**
: Configuration file defining individual tracks and their display settings.

**Trix**
: UCSC's text search index system for fast keyword searching.

**TSS (Transcription Start Site)**
: Genomic position where transcription begins (5' end of transcript).

**TTS (Transcription Termination Site)**
: Genomic position where transcription ends (3' end of transcript, before poly(A) addition).

**2bit File**
: Compressed binary format for storing genome sequences, used by UCSC browsers.

## U

**UCSC (University of California, Santa Cruz) Genome Browser**
: Web-based tool for visualizing genomic data.

**UDC (URL Data Cache)**
: UCSC's caching system for remote files (can cause stale data issues).

---

## File Extensions

| Extension | Description |
|-----------|-------------|
| `.gtf` | Gene Transfer Format (text annotation) |
| `.bb` | bigBed (compressed binary BED) |
| `.as` | AutoSQL schema definition |
| `.2bit` | Compressed genome sequence |
| `.bed` | Browser Extensible Data (text) |
| `.txt` | Classification or tab-delimited data |
| `.ix`, `.ixx` | Trix search index files |

---

## Common Abbreviations

| Abbr | Full Term |
|------|-----------|
| bp | Base pairs |
| kb | Kilobases (1,000 bp) |
| Mb | Megabases (1,000,000 bp) |
| TPM | Transcripts Per Million |
| QC | Quality Control |
| SJ | Splice Junction |
| aa | Amino acids |

---

## See Also

- **[Quick Reference](quick_reference)** - Command cheat sheet
- **[FAQ](faq)** - Common questions
- **[Usage Examples](usage_examples)** - Practical examples

---

