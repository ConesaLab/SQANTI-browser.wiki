# Filtering in UCSC

How to use the interactive filters in UCSC Genome Browser.

---

## Accessing Filters

**Right-click on your track → Select "Configure"**

You'll see dropdown menus, text boxes, and range definition spaces for filtering.

---

## Filter Types

### Range Values (Numeric Data)
<img width="870" height="155" alt="image" src="https://github.com/user-attachments/assets/742a5ffa-8e97-483d-9eea-066480690278" />

Set min/max values:

| Filter | Description | Typical Range |
|--------|-------------|---------------|
| length | Transcript length (bp) | 0 - 150,000 |
| exons | Number of exons | 1 - 400 |
| iso_exp | Expression (TPM) | 0 - 100,000 |
| FL | Full-length reads | 0 - 10,000 |
| diff_to_TSS | Distance to ref TSS (bp) | -100,000 to 100,000 |
| diff_to_TTS | Distance to ref TTS (bp) | -100,000 to 100,000 |
| dist_to_CAGE_peak | Distance to CAGE (bp) | -10,000 to 10,000 |
| dist_to_polyA_site | Distance to polyA (bp) | -10,000 to 10,000 |
| ORF_length | ORF length (aa) | 0 - 50,000 |
| CDS_length | CDS length (bp) | 0 - 50,000 |

### Text Filters (Wildcard Search)
<img width="898" height="118" alt="image" src="https://github.com/user-attachments/assets/78385364-d129-4637-b99f-7de91ee9a737" />

Use `*` as wildcard:

| Filter | Description | Example |
|--------|-------------|---------|
| associated_gene | Gene name | `BRCA1`, `ENSG*` |
| associated_transcript | Reference ID | `ENST00000357654*`, `novel` |

### Dropdown Filters (Categorical Data)
<img width="467" height="263" alt="image" src="https://github.com/user-attachments/assets/0d6fca0f-2954-4531-9515-20560d6f5e2b" />

| Filter | Description | Example Values |
|--------|-------------|----------------|
| structural_category | Isoform type | FSM, ISM, NIC, NNC, genic, antisense, fusion |
| coding | Coding status | coding, non_coding |
| subcategory | Detailed category | mono-exon, multi-exon, 3prime_fragment, 5prime_fragment |
| all_canonical | Splice sites | canonical, non_canonical |
| predicted_NMD | NMD prediction | True, False |
| RTS_stage | RT-switching | True, False |
| within_CAGE_peak | TSS validated | True, False |
| polyA_motif_found | PolyA motif | True, False |

---

## Clear filters

<img width="783" height="67" alt="image" src="https://github.com/user-attachments/assets/75689629-b003-4eec-8cfb-d1a872b375eb" />

## How to Apply Filters

1. **Right-click** on the track
2. Select **"Configure"** (not just track settings)
3. Set your filters:
   - Drag sliders for numeric ranges
   - Type in text boxes (use * wildcard)
   - Select from dropdowns
4. Click **"Submit"**
5. Tracks update to show only matching transcripts

---

## Density Visualization

<img width="287" height="33" alt="image" src="https://github.com/user-attachments/assets/8d6a5291-0bbd-4043-9fe1-f04f2e790ee3" />

Switch to **density mode** to see prevalence of features:
- Helps understand exon diversity
- Shows TSS/TTS variation
- Summarizes regions by feature density

**How:** Track settings → Select "density" visualization mode

---

## Tips and Tricks

| Tip | Why |
|-----|-----|
| Use main track | See all isoforms, color-coded by category |
| Use category tracks | Focus on one structural category |
| Combine filters | Narrow down to specific isoforms |
| Check track HTML | Lists all available filter values |
| Text search supports wildcards | `ENSG*` matches all ENSG IDs |

---

## Example Filters

### Find high-expressed novel coding isoforms:

- structural_category: `novel_in_catalog`
- coding: `coding`
- iso_exp: `> 10` (drag slider)

### Find validated FSM isoforms:

- structural_category: `full-splice_match`
- within_CAGE_peak: `True`

### Find potential NMD targets:

- predicted_NMD: `True`
- coding: `coding`

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Filters not appearing** | Right-click track → "Configure" (not main settings) |
| **Changes not applied** | Click "Submit" after setting filters |
| **Filters reset** | Add `udcTimeout=5` to URL to clear cache |
| **Values missing** | Check track HTML documentation for available values |

---

## See Also

- **[Trix Search](trix_search)** - Text-based search in UCSC
- **[Quick Reference](quick_reference)** - Common commands
- **[Command Line Reference](command_line_reference)** - All options

---