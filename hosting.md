# Hosting Your Hub

Step-by-step guide to hosting your SQANTI-browser track hub for UCSC Genome Browser.

---

## 📦 Hosting Options

Your track hub needs to be **publicly accessible via HTTP/HTTPS**. You can use:

| Option | Best For | Setup Time |
|--------|----------|------------|
| **GitHub Repositories** | Most users, free, easy | 5 minutes |
| **Institutional Server** | Lab/university hosting | Varies |
| **Cloud Storage** | Large files, high traffic | 10 minutes |
| **Personal Web Server** | Full control | Varies |

**All options work equally well with UCSC!** Choose what's easiest for you.

---

## Option 1: GitHub (Recommended for Beginners)

### Quick Steps

1. **Create public repository** on [github.com](https://github.com)
2. **Upload your hub files** (drag & drop or git push)
3. **Get the raw URL** to `hub.txt`
4. **Load in UCSC** (My Data → Track Hubs)

### Getting the Raw URL

Your hub URL must be the **raw** GitHub URL:

```
✅ Correct:
https://raw.githubusercontent.com/username/repo/main/hub.txt

❌ Wrong:
https://github.com/username/repo/blob/main/hub.txt
```

**How to get it:**
- Click on `hub.txt` in your repo → Click **"Raw"** button → Copy URL
<img width="863" height="70" alt="image" src="https://github.com/user-attachments/assets/08df110b-d0f3-4a92-8b35-376d7ae07cef" />

**Or construct it:**
```
https://raw.githubusercontent.com/[username]/[repo]/[branch]/hub.txt
```

### Using Git Command Line (Optional)

```bash
# In your hub directory
git init
git add .
git commit -m "Add SQANTI hub"
git remote add origin https://github.com/username/my-hub.git
git push -u origin main
```

---

## Option 2: Institutional/Lab Server

If your institution provides web hosting:

```bash
# Upload via SCP
scp -r my_hub/ user@server.edu:/public_html/hubs/

# Your hub URL:
http://server.edu/~user/hubs/my_hub/hub.txt
```

**Requirements:**
- Files must be publicly accessible (no authentication)
- Web server must allow direct file access

---

## Option 3: Cloud Storage

### AWS S3

```bash
# Upload and make public
aws s3 cp my_hub/ s3://my-bucket/my_hub/ --recursive --acl public-read

# Your hub URL:
https://my-bucket.s3.amazonaws.com/my_hub/hub.txt
```

### Google Cloud Storage

```bash
# Upload and make public
gsutil -m cp -r my_hub/ gs://my-bucket/
gsutil -m acl ch -u AllUsers:R gs://my-bucket/my_hub/**

# Your hub URL:
https://storage.googleapis.com/my-bucket/my_hub/hub.txt
```

---

## Loading Your Hub in UCSC

**Same steps for all hosting options:**

1. Go to [genome.ucsc.edu](https://genome.ucsc.edu/)  

2. Click **My Data** → **Track Hubs**  

<img width="1115" height="160" alt="image" src="https://github.com/user-attachments/assets/0322060e-3791-4f89-8134-2905541d174f" />  

3. Paste your hub URL in the Connected Hubs tab (must point to `hub.txt`)  

<img width="868" height="341" alt="image" src="https://github.com/user-attachments/assets/881af235-b707-42b8-8010-680fd63745c6" />  

4. Click **Add Hub**  

5. Select genome and navigate to view tracks  

<img width="872" height="328" alt="image" src="https://github.com/user-attachments/assets/d9d70337-ca78-4324-944a-284a65b8fac6" />  

**First time?** Tracks may load in "hide" mode - change to "full" or "pack" to see them.

---

## Updating Your Hub

### After Uploading New Files

1. **Disconnect** the hub in UCSC (My Hubs → Disconnect)
2. Add `udcTimeout=5` to force cache refresh:
   ```
   https://genome.ucsc.edu/cgi-bin/hgTracks?udcTimeout=5
   ```
3. **Reconnect** your hub

### For GitHub

```bash
# Regenerate hub locally
python -m sqanti_browser ...

# Push updates
git add .
git commit -m "Update hub"
git push
```

Then disconnect/reconnect in UCSC as above.

---

## Validation Before Uploading

Always validate your hub locally first:

```bash
# Check hub structure
hubCheck hub.txt

# Test inputs before generating hub
python -m sqanti_browser ... --validate-only
```

This catches errors before you upload!

---

## Common Issues

| Problem | Solution |
|---------|----------|
| **Hub not loading** | • Check URL is public (try in incognito browser)<br>• Verify `hub.txt` is at the URL root<br>• Run `hubCheck hub.txt` locally |
| **Files not found (404)** | • Use relative paths in `trackDb.txt`, not absolute<br>• Check all `.bb` files uploaded |
| **Changes not appearing** | • Disconnect hub<br>• Add `udcTimeout=5` to URL<br>• Reconnect hub |
| **GitHub: Wrong URL format** | Must use `raw.githubusercontent.com`, not regular GitHub URL |

**More help:** See [Troubleshooting](troubleshooting)

---

## ⚠️ Not Recommended

**Dropbox / Google Drive** - Require authentication, don't provide direct file access

**Private repositories** - UCSC cannot access authentication-protected files

---

## See Also

- **[Quick Reference](quick_reference)** - All commands on one page
- **[Usage Examples](usage_examples)** - Generate your hub
- **[Troubleshooting](troubleshooting)** - Detailed error solutions
- **[FAQ](faq)** - Common questions

---