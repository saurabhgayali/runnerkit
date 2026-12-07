# RunnerKit Quick Start

## 60-Second Overview

RunnerKit is a **browser-based GitHub Actions control panel** for AI-assisted development.

1. **Copy this repository** (fork or use as template)
2. **Enable GitHub Pages** in settings
3. **Open** `runner/index.html` in your browser
4. **Enter your GitHub PAT** to authenticate
5. **Click Bootstrap** to install Qwen3.5-2B
6. **Start using** the main app at `www/index.html`

That's it! No local setup required.

## Directory Layout

After bootstrap, the structure is:

```
runner/           ← Bootstrap UI (first-run experience)
  ├── index.html  ← Start here when you first open it
  ├── examples/   ← Reusable prompt library
  └── runtime/    ← Model and runtime setup scripts

www/              ← Main application (after bootstrap)
  └── index.html  ← Redirect here after bootstrap completes

ai-seeds/         ← (Optional) Build seed examples
```

## First-Time Setup

### 1. GitHub Pages

Go to your repository **Settings → Pages**:
- Source: Deploy from a branch
- Branch: `main` / folder: `/` (root)
- Confirm: GitHub Pages URL appears at the top

### 2. Bootstrap UI

Navigate to:
```
https://<your-username>.github.io/<your-repo>/runner/index.html
```

You'll see the bootstrap form.

### 3. Create GitHub PAT

1. Go to https://github.com/settings/personal-access-tokens/new
2. Name: `RunnerKit`
3. Expiration: 90 days
4. Repository access: Select your RunnerKit repo only
5. Scopes: ✅ repo (all), ✅ actions:read_write, ✅ contents:read_write
6. Generate & copy token (save it!)

### 4. Enter Details

Paste the PAT into the bootstrap form with:
- Repository owner: your username
- Repository name: your repo name

Click **Start Bootstrap**.

### 5. Wait for Installation

The workflow runs (~5-10 minutes):
- Checks system resources
- Installs llama.cpp
- Downloads Qwen3.5-2B (1.3 GB)
- Verifies the model
- Returns success

Watch the status update on the page.

### 6. Use Main App

After bootstrap succeeds, navigate to:
```
https://<your-username>.github.io/<your-repo>/www/index.html
```

The main interface loads. You're ready to chat!

## What You Get

✅ **Browser-only**: No local installation, GitHub does the execution
✅ **Free compute**: Uses GitHub Actions (free tier included)
✅ **Persistent**: Sessions saved to your repository
✅ **LLM-powered**: Qwen3.5-2B for instruction interpretation
✅ **Expandable**: Install larger models for complex tasks

## Limitations

⚠️ **Temporary files**: Data on the runner disappears after the job ends
⚠️ **Job time limits**: 6 hours max per job (GitHub Actions limit)
⚠️ **GitHub quotas**: Free tier is limited; check your account
⚠️ **Storage**: 14GB runner disk; plan accordingly

## Common Tasks

### Python Project
```
"Create a Python script that processes CSV files and exports to JSON"
```

### Build an App
Provide a **Build-Seed** (Markdown spec), and RunnerKit builds it in phases.

### Analyze Repository
```
"Inspect my GitHub repo and identify security issues"
```

### Temporary Web Preview
```
"Start a local dev server for my Next.js app and share a preview link"
```

## Troubleshooting

**Bootstrap workflow fails?**
- Check the Actions log for details
- Verify PAT has correct permissions
- Confirm you have enough disk/RAM (3GB free)

**Main app doesn't load?**
- Refresh the page (Ctrl+Shift+R)
- Check browser console for errors
- Verify GitHub Pages is enabled

**Model seems slow?**
- Qwen3.5-2B is for orchestration, not intensive work
- It processes ~20-50 tokens/second on CPU
- Use it to understand tasks, then delegate to larger models

**Lost my PAT?**
- It's stored in browser memory only (security)
- Refresh the page → re-enter PAT
- Never store in localStorage or commit to repo

## Documentation

- **Full guide**: `DEPLOY.md` (setup and troubleshooting)
- **Architecture**: `architecture.md` (system design)
- **Features**: `features.md` (what RunnerKit can do)
- **Roadmap**: `roadmap.md` (what's coming)
- **Model details**: `MODEL.md` (why Qwen3.5-2B)

## Next Steps

1. ✅ Set up GitHub Pages
2. ✅ Open `runner/index.html`
3. ✅ Run bootstrap
4. ✅ Open `www/index.html`
5. ✅ Explore examples
6. 🔄 Chat and execute tasks

## Security Notes

🔒 **PAT is in browser memory only**
- Not stored in localStorage
- Not visible in URLs
- Cleared if you close the tab
- If you refresh, re-enter it

🔒 **Never commit secrets**
- Repository is likely public
- Keep sensitive data out of HTML/CSS/JS
- Use fine-grained PATs

🔒 **Restrict PAT scope**
- Limit to this repository only
- Limit to only needed permissions
- Set short expiration (30-90 days)

## Getting Help

- 📖 Read the docs (links above)
- 🐛 Check GitHub Actions logs for errors
- 💬 Open an issue on the main repository

---

**You're ready!** 🚀

Go to `runner/index.html` and start building.
