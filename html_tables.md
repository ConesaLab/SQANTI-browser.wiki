# Interactive HTML Tables

Explore your data **offline** with interactive, filterable HTML reports - no UCSC account needed!

---

## 💡 What Are HTML Tables?

When you use the `--tables` flag, SQANTI-browser generates **beautiful, interactive HTML reports** that let you explore your classification data in any web browser.

```bash
python -m sqanti_browser \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output my_hub \
    --genome hg38 \
    --tables  ✨
```

**Output:** Self-contained HTML files in `output_dir/table_reports/` 📁

**No installation, no login, no internet needed!** Just open in your browser and start exploring! 🚀

---

## 📂 What's Included

### A Complete Table and One Table Per Category

Besides a file for the whole transcriptome, each structural category gets its own interactive HTML file:

```
table_reports/
├── 🔵 full-splice_match_isoforms.html
├── 🟠 incomplete-splice_match_isoforms.html
├── 🟢 novel_in_catalog_isoforms.html
├── 🔴 novel_not_in_catalog_isoforms.html
├── ⚫ genic_isoforms.html
├── 🔷 antisense_isoforms.html
├── 🟡 fusion_isoforms.html
├── 🟤 intergenic_isoforms.html
└── 🔶 genic_intron_isoforms.html
└── 😎 complete_transcriptome_isoforms.html
```

**Each file:** All isoforms of that category + all 50+ classification metrics

---

## ✨ 5 Powerful Features

### 1. 🎯 Interactive Filtering

**Dropdown filters** for categorical data:
- 📊 structural_category
- 🧬 coding status  
- 📑 subcategory
- ✅ predicted_NMD
- 🏷️ FSM_class
- 🔄 RTS_stage
- 📍 within_CAGE_peak
- 🎯 polyA_motif_found

**Range filtering** for numeric data:
- 📏 length, exons
- 📈 iso_exp, gene_exp, FL
- 📐 diff_to_TSS, diff_to_TTS
- 🎯 dist_to_CAGE_peak, dist_to_polyA_site

### 2. 🔄 Sortable Columns

Click any column header:
- 👆 **First click:** Sort ascending ↑
- 👆 **Second click:** Sort descending ↓
- Works on **all** columns!

### 3. 🔍 Free Text Search

Global search box filters:
- Find genes: `BRCA1` 🧬
- Find isoforms: `PB.1234.1` 🔬
- Find anything: Works across all data! ⚡

### 4. 💾 Export to CSV

**Download your filtered results:**
1. 🎛️ Apply your filters
2. 🖱️ Click **"Export to CSV"**
3. 💾 Download only visible rows
4. 📊 Open in Excel/R/Python

Perfect for downstream analysis! 🔬

### 5. 🎪 Generate Trix String

**Magic button** that creates UCSC search strings!

**🎨 Filter-based mode:**
1. Set dropdown filters (e.g., coding + high expression)
2. Click **"Generate Trix String"**
3. Copy the string
4. Paste into UCSC → **Boom!** All matching isoforms appear 🎆

**🎯 Row-based mode:**
1. Click any isoform row (turns blue 💙)
2. Click **"Generate Trix String"**
3. Copy the string
4. Paste into UCSC → Jump directly to that isoform! 🎯

---

<img width="1311" height="610" alt="image" src="https://github.com/user-attachments/assets/78d870ec-8097-43a5-bb88-197d056f9204" />
<img width="1310" height="722" alt="image" src="https://github.com/user-attachments/assets/122d64f3-57ea-4155-aeae-889e89f3f5fa" />

## 🎯 Real-World Use Cases

### 📄 Publication Data Sharing

Share with collaborators who don't have UCSC accounts:
- Self-contained (just send the HTML file!)
- Works in any browser
- No installation needed
- Can export filtered subsets to CSV

### 🔬 Quick Data Exploration

Browse offline, on your laptop, anywhere:
- Fast filtering (no internet lag)
- Sort by any metric
- Search for specific genes
- Discover interesting patterns

### 🛡️ Quality Control

Sanity-check your data before visualization:
- Count isoforms per category
- Check expression distributions  
- Find potential issues (low coverage, missing polyA)
- Identify specific isoforms for follow-up

### 📚 Supplementary Materials

**Perfect for paper supplements:**
- Interactive
- Self-contained
- Filterable and sortable
- Exportable for reanalysis

---

## 🚀 Example Workflows

### 🏆 Find High-Confidence Novel Isoforms

1. Open `novel_in_catalog_isoforms.html`
2. Set filters:
   - coding: `coding`
   - FL: `> 10` (10:)
   - within_CAGE_peak: `True`
3. Click "Export to CSV"
4. 🎉 **Result:** Novel coding isoforms with solid evidence!

### ✨ Generate UCSC Search for Validated FSM

1. Open `full-splice_match_isoforms.html`
2. Set filters:
   - within_CAGE_peak: `True`
   - polyA_motif_found: `True`
3. Click "Generate Trix String"
4. Copy the generated string
5. Paste into UCSC search box
6. 🎆 **Boom!** All validated FSM isoforms appear in the browser!

### 👀 Find NMD Candidates

1. Open any category table
2. Set filters:
   - predicted_NMD: `True` ⚠️
   - coding: `coding`
3. Sort by `iso_exp` (click header, descending)
4. Identify top expressed NMD targets
5. Click row → "Generate Trix String" → View in UCSC!

---

## 🔧 Technical Details

### 📋 All Columns Included

Tables include **50+ metrics** from your classification file:
- Isoform ID
- structural_category  
- associated_gene, associated_transcript
- coding status
- length, exons
- Expression: iso_exp, gene_exp, FL
- Reference distances: diff_to_TSS, diff_to_TTS
- Validation: within_CAGE_peak, dist_to_CAGE_peak
- ORF info: ORF_length, CDS_length
- And much more! 🎉

**⚠️ Exception:** `ORF_seq` excluded by default (too huge!). Use `python src/filter_isoforms.py --include-sequences` if you really need it.

### 🌐 Browser Compatibility

Works everywhere:
- ✅ Chrome/Chromium
- ✅ Firefox
- ✅ Safari
- ✅ Edge

**Zero installation!** Pure HTML + JavaScript magic ✨

### 📦 File Sizes

| Dataset Size | File Size | Load Time |
|--------------|-----------|-----------|
| Small (~1K) | 100-500KB | Instant ⚡ |
| Medium (~10K) | 1-5MB | Fast 🚀 |
| Large (~100K) | 10-50MB | Slower 🐢 |

**💡 Tip:** Even large files work, they just take a few seconds to load!

---

## 🎓 Advanced: Standalone Generation

Generate HTML tables **without** creating a UCSC hub:

```bash
python src/filter_isoforms.py \
    --classification classification.txt \
    --output-dir reports
```

**Use case:** Just want shareable HTML tables, don't need UCSC visualization 📊

**With ORF sequences:**
```bash
python src/filter_isoforms.py \
    --classification classification.txt \
    --output-dir reports \
    --include-sequences
```

**⚠️ Warning:** ORF sequences make files MUCH larger!

---

## 💡 Pro Tips

| Tip | Why |
|-----|-----|
| Always use `--tables` | Incredibly useful for data exploration! |
| Start with category tables | Pre-filtered to what you care about |
| Use Trix String generator | Jump to specific isoforms in UCSC instantly! |
| Export filtered subsets | Create custom lists for analysis |
| Share with collaborators | No UCSC account? No problem! |
| Works on tablets/phones | Explore your data anywhere! |

---

## ⚠️ Limitations

| What It Can't Do | Use This Instead |
|------------------|------------------|
| Show genome context | UCSC track hub 🌐 |
| Live filtering with genome | UCSC browser filters 🔍 |
| Handle range filters in Trix | Manual copy-paste 📋 |
| Load 100MB+ files quickly | Split by category or filter before export 🔪 |

**Bottom line:** HTML tables = amazing for data exploration. UCSC hub = amazing for genome visualization. Use both! 🎉

---

## 📚 See Also

- **[Quick Reference](quick_reference)** - Fast command examples
- **[Usage Examples](usage_examples)** - When to use --tables
- **[Filtering in UCSC](filtering_in_UCSC)** - Browser-based filtering
- **[Trix Search](trix_search)** - Search syntax for generated strings
- **[Output Files](output_files)** - All generated files explained

---

