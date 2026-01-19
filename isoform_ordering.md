# Isoform Ordering

Control how transcripts are displayed in UCSC Genome Browser.

---

## Quick Summary

Use `--sort-by` to prioritize which isoforms appear first **within each genomic position**:

```bash
python sqanti3_to_UCSC.py ... --sort-by iso_exp
```

⚠️ **Important:** You cannot globally reorder by expression due to bigBed format requirements.

---

## How Sorting Works

### Three-Level Hierarchy

1. **Genomic Position** (required by bigBed, cannot change)
   - Sorted by chromosome, then start coordinate
   
2. **Reference Transcript** (automatic)
   - Groups isoforms from same reference

3. **Your Chosen Metric** (optional, set with `--sort-by`)
   - Sorts within each group

---

## Available Sort Options

| Option | Sorts By | Order |
|--------|----------|-------|
| `none` | No sorting (default) | Arbitrary |
| `FL` | Full-length reads | Most first |
| `length` | Transcript length | Longest first |
| `iso_exp` | Short read expression for this isoform | Highest first |
| `diff_to_TSS` | Distance to reference TSS | Closest first |
| `diff_to_TTS` | Distance to reference TTS | Closest first |
| `dist_to_CAGE_peak` | Distance to CAGE peak | Closest first |
| `dist_to_polyA_site` | Distance to polyA site | Closest first |

---

## Examples

### Sort by expression (recommended):
```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --genome hg38 \
    --output my_hub \
    --sort-by iso_exp
```

### Sort by length:
```bash
python sqanti3_to_UCSC.py ... --sort-by length
```

### Sort by CAGE validation:
```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --genome hg38 \
    --output my_hub \
    --CAGE_peak CAGE_peaks.bed \
    --sort-by dist_to_CAGE_peak
```

---

## Understanding the Limitation

**Why can't I globally sort by expression?**

BigBed format (required by UCSC) **must** be sorted by genomic position first. This is not a SQANTI-browser limitation - it's how UCSC works.

### What This Means

✅ **Within same position:** Sorted by your metric  
✅ **Same reference group:** Sorted by your metric  
❌ **Different positions:** Cannot reorder  

### Example

Gene X has 4 isoforms:
- Isoform A: position 1000, expression 100
- Isoform B: position 1000, expression 50
- Isoform C: position 1050, expression 200 (highest!)
- Isoform D: position 1050, expression 10

**Display order with `--sort-by iso_exp`:**
1. Isoform A (pos 1000, exp 100) ← shown first in group 1
2. Isoform B (pos 1000, exp 50)
3. Isoform C (pos 1050, exp 200) ← highest overall, but shown in group 2
4. Isoform D (pos 1050, exp 10)

Isoform C has highest expression but appears 3rd because it starts at position 1050.

---

## Handling Missing Data

If your sort column has NA values:

1. Warning printed to console
2. NA values sorted last
3. If all NA or sort fails → falls back to `none`

---

## Tips

| Tip | Why |
|-----|-----|
| Use `iso_exp` | See highest-expressed first within each position |
| Use `none` (default) | Fastest processing, no sorting overhead |
| Use `dist_to_CAGE_peak` | Prioritize validated TSS |
| Use `FL` | Prioritize well-supported isoforms |

---

## See Also

- **[Command Line Reference](command_line_reference)** - All sort options
- **[Usage Examples](usage_examples)** - Examples with sorting
- **[Quick Reference](quick_reference)** - Quick commands

---
