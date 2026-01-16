# Installation

Quick guide to installing SQANTI-browser and its dependencies.

---

## Quick Decision

| If you have... | Use this method | Time |
|----------------|-----------------|------|
| Conda/Mamba | **Option 1: Conda** (easiest) | 2 min |
| No conda | **Option 2: Auto-install script** | 5 min |
| Want manual control | Option 3: Manual | 10 min |

---

## Option 1: Conda (Recommended)

**Easiest method** - installs everything with one command:

```bash
# Clone repository
git clone https://github.com/conesalab/SQANTI-browser.git
cd SQANTI-browser

# Install all tools
conda install -c bioconda \
    ucsc-gtftogenepred \
    ucsc-genepredtobed \
    ucsc-bedtobigbed \
    ucsc-ixixx \
    ucsc-hubcheck \
    ucsc-twobitinfo \
    ucsc-fatotwobit

# Install Python dependencies
pip install -r requirements.txt
```

Done! Skip to [Verify Installation](#verify-installation).

---

## Option 2: Auto-Install Script

**If you don't have conda** - automated script downloads tools:

```bash
# Clone repository
git clone https://github.com/conesalab/SQANTI-browser.git
cd SQANTI-browser

# Run installer (downloads UCSC tools to ./bin)
bash install_ucsc_tools.sh

# Install Python dependencies
pip install -r requirements.txt
```

The script installs tools to `./bin/` and adds them to your PATH.

---

## Option 3: Manual Installation

<details>
<summary><b>Click to expand manual installation</b></summary>

### Download UCSC Tools

**For Linux:**
```bash
mkdir -p ~/bin
cd ~/bin
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/gtfToGenePred
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/genePredToBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/bedToBigBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/ixIxx
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/hubCheck
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/twoBitInfo
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/faToTwoBit
chmod +x *
```

**For macOS:**
```bash
mkdir -p ~/bin
cd ~/bin
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/gtfToGenePred
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/genePredToBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/bedToBigBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/ixIxx
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/hubCheck
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/twoBitInfo
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/faToTwoBit
chmod +x *
```

### Add to PATH

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc  # or ~/.zshrc
source ~/.bashrc  # or source ~/.zshrc
```

### Install Python Dependencies

```bash
pip install pandas
```

</details>

---

## Verify Installation

Test that everything works:

```bash
python test_installation.py
```

**Expected output:**
```
Testing UCSC tools...
  ✓ gtfToGenePred - Found
  ✓ genePredToBed - Found
  ✓ bedToBigBed - Found
  ✓ ixIxx - Found
  ✓ hubCheck - Found
  All UCSC tools are available!

Testing Python dependencies...
  ✓ pandas - Available
  All Python dependencies are available!

🎉 All tests passed!
```

---

## Quick Test

Try the example to make sure everything works:

```bash
python sqanti3_to_UCSC.py \
    --gtf example/SQANTI3_QC_output/example_corrected.gtf \
    --classification example/SQANTI3_QC_output/example_classification.txt \
    --output test_hub \
    --genome hg38
```

Should complete in ~1 minute without errors.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **"command not found"** | Tools not in PATH. Run: `export PATH="$HOME/bin:$PATH"` |
| **Permission denied** | Don't use `sudo`. Install to `~/bin` instead of `/usr/local/bin` |
| **Test script fails** | Run `python test_installation.py` to see which tool is missing |
| **wget not found** | Install wget: `brew install wget` (macOS) or `apt-get install wget` (Linux) |

**Still having issues?** See [Troubleshooting](troubleshooting) for detailed solutions.

---

## What Gets Installed?

| Tool | Purpose | When Needed |
|------|---------|-------------|
| gtfToGenePred | GTF → GenePred | Always |
| genePredToBed | GenePred → BED | Always |
| bedToBigBed | BED → bigBed | Always |
| ixIxx | Create search index | Always |
| hubCheck | Validate hub | Recommended |
| twoBitInfo | Extract chrom sizes | Custom genomes |
| faToTwoBit | Create .2bit files | Custom genomes |
| pandas | Data processing | Always |

---

## Next Steps

✅ Installation complete! Now:

1. **[Quick Reference](quick_reference)** - See example commands
2. **[Usage Examples](usage_examples)** - Convert your data
3. **[Hosting Guide](hosting)** - Upload to UCSC

---

