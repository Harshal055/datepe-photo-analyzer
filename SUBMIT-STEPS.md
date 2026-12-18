# How to send the 3 links the recruiter asked for

The recruiter wants, in this format:
1. Google Drive folder link (demo video + sample report + write-up) — "Anyone with the link"
2. Live link of your project
3. GitHub link

Here is the status of each and exactly what to do.

---

## ✅ 2. Live link — DONE
Your tool is live here (you can share this link):

**https://claude.ai/artifact/SBxUdGe1ZdiW4rZy3CMusU**

(If you prefer a GitHub Pages / Netlify link instead, see the GitHub step — turning on
GitHub Pages gives you a live link too.)

---

## 📁 1. Google Drive folder — needs 3 files inside it
You can only finish this once these 3 files exist. Two of them must be made by YOU:

- **Demo video** — YOU record it (I can't record your screen). Open `index.html`,
  upload a photo, show the verdict / rating / reasons / improvements. Script is in
  `README-and-DEMO-SCRIPT.md`. Record with Windows Game Bar (press `Win + G`).
- **Sample report** — ready: `SAMPLE-REPORT.md` (or export the tool's own report with
  the "Copy text report" button and paste into a Word doc).
- **Write-up** — YOU write it in your own words (the assignment bans AI for this part).
  Use `WRITE-UP-NOTES.md` as your facts. Save it as a PDF or Word file.

Then:
1. Go to drive.google.com → **New → Folder** → name it `DatePe Assignment - Harshal`.
2. Open the folder → drag the 3 files in (video, sample report, write-up).
3. Right-click the folder → **Share** → under "General access" pick **Anyone with the
   link** → **Copy link**.

That copied link is link #1.

---

## 🐙 3. GitHub link — your files are ready to push
Your project files are in `D:\DatePe-Photo-Analyzer\`. To put them on GitHub:

**Easiest (website, no commands):**
1. Go to github.com → **New repository** → name `datepe-photo-analyzer` → Public → Create.
2. On the new repo page click **"uploading an existing file"**.
3. Drag in `index.html` and `README.md` (you can add the others too) → **Commit**.
4. (Optional live link) repo **Settings → Pages → Branch: main → Save**. After a minute
   it gives you a live URL too.
5. Copy the repo URL (like `https://github.com/yourname/datepe-photo-analyzer`).

**Or with commands** (if you have Git installed), run inside `D:\DatePe-Photo-Analyzer`:
```
git init
git add index.html README.md SAMPLE-REPORT.md
git commit -m "DatePe Profile Photo Analyzer"
git branch -M main
git remote add origin https://github.com/YOURNAME/datepe-photo-analyzer.git
git push -u origin main
```

That repo URL is link #3.

---

## Then reply to the recruiter like this:
> Hi, here is my submission:
> 1. Google Drive folder: <paste Drive link>
> 2. Live link: https://claude.ai/artifact/SBxUdGe1ZdiW4rZy3CMusU
> 3. GitHub: <paste GitHub link>
> Thank you!
