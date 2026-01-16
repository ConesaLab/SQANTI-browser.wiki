# SQANTI-browser Documentation

Welcome to the SQANTI-browser documentation! This tool converts SQANTI3 transcriptome analysis outputs into UCSC Genome Browser track hubs.

## Documentation

📖 **[See the Wiki](../../wiki)** for detailed documentation:

- [Installation Guide](Installation)
- [Usage Examples](Usage-Examples)
- [Working with Custom Genomes](Custom-Genomes) (2bit files)
- [SQANTI-reads Integration](SQANTI-reads-Integration) - Multi-sample experiments
- [Filtering in UCSC](Filtering-in-UCSC)
- [Trix Search Syntax](Trix-Search)
- [Isoform Ordering](Isoform-Ordering)
- [Command Line Reference](Command-Line-Reference)
- [Output File Formats](Output-Files)
- [Troubleshooting](Troubleshooting)

## Features

| Feature | Description |
|---------|-------------|
| 🎨 Color-coded transcripts | Automatic coloring by structural category |
| 📋 Dropdown filters | Easy filtering with dropdown menus |
| 📊 Range sliders | Numeric filtering with sliders |
| 🔎 Trix search | Full-text search in UCSC browser |
| 📈 Interactive HTML tables | Sortable, filterable, exportable tables |
| 🗂️ Per-category tracks | Separate tracks for each category |

## Getting Started

1. **Install** the required tools: [Installation Guide](Installation)
2. **Run** the converter: [Usage Examples](Usage-Examples)
3. **Upload** to UCSC and explore your data!

## Color Legend

| Category | Color | Hex Code | Description |
|----------|-------|----------|-------------|
| Full-splice match | Blue | <span style="color:#6BAED6">#6BAED6</span> | Perfect match to reference |
| Incomplete-splice match | Orange | <span style="color:#FC8D59">#FC8D59</span> | Partial match to reference |
| Novel in catalog | Green | <span style="color:#78C679">#78C679</span> | Novel combination of known junctions |
| Novel not in catalog | Red | <span style="color:#EE6A50">#EE6A50</span> | Contains novel junctions |
| Genic | Gray | <span style="color:#969696">#969696</span> | Overlaps gene but no splice match |
| Antisense | Teal | <span style="color:#66C2A4">#66C2A4</span> | Antisense to annotated gene |
| Fusion | Gold | <span style="color:#DAA520">#DAA520</span> | Spans multiple genes |
| Intergenic | Salmon | <span style="color:#E9967A">#E9967A</span> | Between annotated genes |
| Genic intron | Cyan | <span style="color:#41B6C4">#41B6C4</span> | Within intron of annotated gene |

## Support

- [GitHub Issues](../issues) - Report bugs or request features
- [SQANTI3 Documentation](https://github.com/ConesaLab/SQANTI3/wiki) - SQANTI3 reference
- [UCSC Track Hub Documentation](https://genome.ucsc.edu/goldenPath/help/hgTrackHubHelp.html) - UCSC reference

