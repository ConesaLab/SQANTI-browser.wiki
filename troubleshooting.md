# Troubleshooting

Solutions to common problems.

---

## Quick Checks

Before diving into specific issues:

```bash
# Test your installation
python tests/test_sqanti_browser.py --install-only

# Validate inputs before processing
python -m sqanti_browser ... --validate-only

# Validate generated hub
hubCheck hub.txt
```

---

## Installation Issues

### UCSC Tools Not Found

**Error:** `gtfToGenePred: command not found`

**Solutions:**
```bash
# Option 1: Run installer
bash install_ucsc_tools.sh

# Option 2: Add to PATH
export PATH="/path/to/tools:$PATH"

# Make permanent (add to ~/.bashrc or ~/.zshrc)
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
```

### Python Dependencies Missing

**Error:** `ModuleNotFoundError: No module named 'pandas'`

**Solution:**
```bash
pip install -r requirements.txt
# or
pip install pandas
```

---

## Hub Loading Issues

### Hub Not Loading in UCSC

**Problem:** Hub URL doesn't work

**Checklist:**
1. ✅ Files publicly accessible (no authentication)
2. ✅ Using correct hub.txt URL
3. ✅ All referenced files exist
4. ✅ For GitHub: using **raw** URL (`raw.githubusercontent.com`)
5. ✅ Repository is **public** (not private)

**Test it:**
```bash
# Validate before upload
hubCheck hub.txt

# After upload, validate remote hub
hubCheck https://your-server.com/path/to/hub.txt
```

### Common hubCheck Errors

| Error | Solution |
|-------|----------|
| `can't open hub.txt` | Check file path and permissions |
| `genome not found` | Verify genomes.txt references correct assembly |
| `trackDb.txt missing` | Ensure trackDb.txt in genome directory |
| `bigDataUrl not found` | Check all .bb files exist at paths |
| `can't open bigBed` | Regenerate bigBed files |

---

## Tracks Not Updating

**Problem:** Changes not appearing after regenerating hub

**Solutions:**

1. **Clear UCSC cache** - Add to URL:
   ```
   https://genome.ucsc.edu/cgi-bin/hgTracks?udcTimeout=5&...
   ```
   Or change `hgTracks?` to `hgTracks?udcTimeout=5&`

2. **Disconnect and reconnect** hub in UCSC

3. **Hard refresh browser** (Ctrl+F5 / Cmd+Shift+R)

4. **Wait 5-10 minutes** for server CDN to update

---

## Filter Issues

### Filters Not Appearing

**Problem:** No dropdowns or sliders

**Solutions:**

1. **Right-click track** → **"Configure"** (not main settings page)
2. **Clear cache:** Add `udcTimeout=5` to URL
3. **Check track visibility:** Set to "full" or "pack" (not "hide")
4. **Regenerate hub** with latest SQANTI-browser version

### Filters Not Working

**Problem:** Setting filters has no effect

**Solutions:**

1. Make sure to click **"Submit"** after setting filters
2. Try disconnecting and reconnecting the hub
3. Verify bigBed file created successfully
4. Clear cache with `udcTimeout=5`

---

## Search Issues

### Trix Search Returns Nothing

**Problem:** Search box returns "no results"

**Solutions:**

1. Check `trix.ix` and `trix.ixx` files exist in hub directory
2. Verify `trackDb.txt` has `searchTrix` directive
3. Use correct syntax: `structural_category_novel_in_catalog`
4. Try disconnecting and reconnecting hub
5. Clear cache: `udcTimeout=5`

**Test locally:**
```bash
# Check files exist
ls output_dir/genome/trix.*

# Should see: trix.ix and trix.ixx
```

---

## Processing Errors

### bedToBigBed Fails

**Error:** `bedToBigBed failed` or `file not sorted`

**Solutions:**

1. **Check chromosome names** match genome assembly
2. **Remove special characters** from transcript IDs
3. **Use --keep-temp** to inspect intermediate files:
   ```bash
   python -m sqanti_browser ... --keep-temp
   ```

### Memory Issues

**Problem:** Out of memory error

**Solutions:**

1. Close other applications
2. Use machine with more RAM (4GB+ recommended)
3. Use `--no-category-tracks` to reduce processing:
   ```bash
   python -m sqanti_browser ... --no-category-tracks
   ```

### Validation Tracks Filtered Out

**Warning:** `Filtered CAGE peaks: 100/10000 peaks kept`

**Explanation:** This is **normal**. SQANTI-browser only includes peaks on chromosomes in your transcriptome data. If your data is chr22 only, peaks from other chromosomes are filtered out.

---

## Debugging Tools

### Validate Inputs Only

Check inputs without processing:
```bash
python -m sqanti_browser ... --validate-only
```

### Dry Run

Process data but skip bigBed creation:
```bash
python -m sqanti_browser ... --dry-run
```

### Keep Temporary Files

Preserve intermediate files for inspection:
```bash
python -m sqanti_browser ... --keep-temp
```

---

## Version Issues

### Check Versions

```bash
# Python version (need 3.7+)
python --version

# pandas version (need 1.0+)
python -c "import pandas; print(pandas.__version__)"

# UCSC tools
gtfToGenePred 2>&1 | head -1
bedToBigBed 2>&1 | head -1
```

---

## Getting Help

**Still stuck?**

1. Check [GitHub Issues](https://github.com/ConesaLab/SQANTI-browser/issues)
2. Run `python tests/test_sqanti_browser.py --install-only`
3. Open new issue with:
   - Error message (full output)
   - Command used
   - Input file sizes
   - System info (OS, Python version)
   - Output of `tests/test_sqanti_browser.py --install-only`

---

## See Also

- **[FAQ](faq)** - Common questions
- **[Installation](installation)** - Setup help
- **[Quick Reference](quick_reference)** - Common commands

---



---

