## Prerequisites

### Required Software

1. **Python 3.7+** with pandas
2. **UCSC Command-line Tools**:
   - `gtfToGenePred` - Convert GTF to genePred format
   - `genePredToBed` - Convert genePred to BED format
   - `bedToBigBed` - Convert BED to bigBed format
   - `ixIxx` - Create Trix search indexes
   - `hubCheck` - Validate hub structure
   - `twoBitInfo` - Extract chromosome sizes from .2bit files
   - `faToTwoBit` - Create .2bit files from FASTA

## Installation Methods

### Option A: Automatic Installation (Recommended)

```bash
# Clone the repository
git clone https://github.com/conesalab/SQANTI-browser.git
cd SQANTI-browser

# Install UCSC tools
bash install_ucsc_tools.sh

# Install Python dependencies
pip install -r requirements.txt
```

### Option B: Manual Installation

#### 1. Download UCSC Tools

**Linux:**
```bash
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/gtfToGenePred
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/genePredToBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/bedToBigBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/ixIxx

chmod +x gtfToGenePred genePredToBed bedToBigBed ixIxx
sudo mv gtfToGenePred genePredToBed bedToBigBed ixIxx /usr/local/bin/
```

**macOS:**
```bash
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/gtfToGenePred
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/genePredToBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/bedToBigBed
wget http://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/ixIxx

chmod +x gtfToGenePred genePredToBed bedToBigBed ixIxx
sudo mv gtfToGenePred genePredToBed bedToBigBed ixIxx /usr/local/bin/
```

#### 2. Install Python Dependencies

```bash
pip install pandas
```

### Option C: Conda Installation (Recommended for All Tools)

```bash
# Install all UCSC tools at once
conda install -c bioconda \
    ucsc-gtftogenepred \
    ucsc-genepredtobed \
    ucsc-bedtobigbed \
    ucsc-ixixx \
    ucsc-hubcheck \
    ucsc-twobitinfo \
    ucsc-fatotwobit

# Install Python dependencies
pip install pandas
```

**Note:** This installs all tools needed for basic usage AND advanced features (custom genomes, hub validation).

## Verify Installation

Run the test script to verify everything is installed correctly:

```bash
python test_installation.py
```

Expected output:
```
Testing UCSC tools...
  ✓ gtfToGenePred - Found
  ✓ genePredToBed - Found
  ✓ bedToBigBed - Found
  ✓ ixIxx - Found
  All UCSC tools are available!

Testing Python dependencies...
  ✓ pandas - Available
  All Python dependencies are available!

🎉 All tests passed!
```

## Troubleshooting

### Tools not found in PATH

If tools are installed but not found, add them to your PATH:

```bash
export PATH="/path/to/ucsc/tools:$PATH"
```

Add this line to your `~/.bashrc` or `~/.zshrc` to make it permanent.

---

## See Also

- **[Quick Reference](quick_reference.md)** - Command cheat sheet
- **[Usage Examples](usage_examples.md)** - Start converting your data
- **[Troubleshooting](troubleshooting.md)** - Common installation issues

---

**[← Back to Home](home.md)**

### Permission denied

If you get permission errors when installing to `/usr/local/bin/`:

```bash
# Install to user directory instead
mkdir -p ~/bin
mv gtfToGenePred genePredToBed bedToBigBed ixIxx ~/bin/
export PATH="$HOME/bin:$PATH"
```
