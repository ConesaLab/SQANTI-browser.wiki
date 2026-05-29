# Trix Search

Powerful text-based search in the UCSC Genome Browser search box.

---

## Quick Start

Type search terms into the UCSC search box (top of page) to find transcripts.

<img width="574" height="56" alt="image" src="https://github.com/user-attachments/assets/0920479a-32ea-4d33-9d38-7f12f7806e7e" />

---

## Basic Search

| Search | Finds | Example |
|--------|-------|---------|
| Isoform ID | Exact isoform | `PB.1234.1` |
| Gene name | All isoforms of gene | `BRCA1` |
| Gene ID | By Ensembl ID | `ENSG00000012048` |

---

## Advanced Search (Prefixed Terms)

Add prefixes to filter by attributes:

### Structural Categories

```
structural_category_full-splice_match
structural_category_novel_in_catalog
structural_category_novel_not_in_catalog
structural_category_incomplete-splice_match
structural_category_genic
structural_category_antisense
structural_category_fusion
structural_category_intergenic
```

### Other Attributes

| Search Term | Description |
|-------------|-------------|
| `strand_plus` | Plus strand only |
| `strand_minus` | Minus strand only |
| `coding_coding` | Coding transcripts |
| `coding_non_coding` | Non-coding transcripts |
| `subcategory_mono-exon` | Mono-exonic transcripts |
| `bite_True` | BITE isoforms |
| `predicted_NMD_True` | NMD candidates |
| `polyA_motif_found_True` | Has polyA motif |
| `RTS_stage_True` | RT-switching detected |
| `within_CAGE_peak_True` | TSS validated by CAGE |

---

## Combining Terms

Use spaces for AND logic (all terms must match):

```
BRCA1 structural_category_novel_in_catalog coding_coding
```

Finds: Novel coding isoforms of BRCA1

```
structural_category_full-splice_match within_CAGE_peak_True
```

Finds: FSM isoforms with validated TSS

```
predicted_NMD_True strand_plus
```

Finds: NMD candidates on plus strand

---

## Example Searches

### All FSM isoforms:
```
structural_category_full-splice_match
```

### Coding NIC on minus strand:
```
structural_category_novel_in_catalog strand_minus coding_coding
```

### Mono-exon transcripts:
```
subcategory_mono-exon
```

### Validated novel isoforms:
```
structural_category_novel_in_catalog within_CAGE_peak_True
```

---

## Using HTML Reports

The interactive HTML tables include a **"Generate Trix String"** button:

1. **Filter-based:** Set filters → Click "Generate Trix String"
<img width="763" height="304" alt="image" src="https://github.com/user-attachments/assets/31118d14-8076-4988-b280-c1bfb98157aa" />

2. **Row-based:** Click isoform row (turns blue) → Click "Generate Trix String"

3. **Copy** generated string → **Paste** into UCSC search box
<img width="333" height="158" alt="image" src="https://github.com/user-attachments/assets/41087d43-b4cf-4aa0-9bab-0701b23be9e7" />


---

## Limitations

❌ **No numeric ranges** - Trix is text-only (use track filters instead)  
❌ **No OR logic** - Only AND (all terms must match)  
✅ **Case-insensitive** - `brca1` = `BRCA1`  
✅ **Partial matches** - Works for gene names and IDs  

**For complex filtering:** Use track's built-in dropdown/slider filters (right-click → Configure)

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **No results** | Check spelling, use prefixed terms (`structural_category_X`) |
| **Search box missing** | Trix files may not be generated - check hub directory |
| **Not updating** | Add `udcTimeout=5` to URL, disconnect/reconnect hub |

---

## See Also

- **[Filtering in UCSC](filtering_in_UCSC)** - Interactive filters (dropdowns/sliders)
- **[Quick Reference](quick_reference)** - Search examples cheat sheet
- **[Command Line Reference](command_line_reference)** - All options

---