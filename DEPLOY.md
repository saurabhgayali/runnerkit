# RunnerKit Deployment Guide

## Quick Start (5 minutes)

### 1. Set up GitHub Pages

```bash
# In your repository settings:
# Settings → Pages → Source: Deploy from a branch
# Branch: main (or your default branch)
# Folder: / (root)
```

### 2. First-run Bootstrap

After enabling Pages, the site will be available at:
```
https://<username>.github.io/<repository-name>/runner/index.html
```

**Bootstrap flow:**
1. Open the bootstrap page
2. Generate a fine-grained GitHub PAT:
   - Go to https://github.com/settings/personal-access-tokens/new
   - Scopes: `repo` (all), `actions:read`, `contents:read_write`
   - Restrict to your repository
3. Enter the PAT and repository details
4. Click "Start Bootstrap"
5. Wait for the workflow to complete (2-5 minutes)
6. After success, **redirect GitHub Pages to `/www/index.html`**

### 3. Main Application

After bootstrap completes:
```
https://<username>.github.io/<repository-name>/www/index.html
```

The main application UI loads and you can start using RunnerKit.

## Detailed Setup

### A. Create Your Repository

**Option 1: Fork this repository**
```bash
# On GitHub:
# Fork saurabhgayali/runnerkit
# Or use "Use this template" if available
```

**Option 2: Clone and push to a new repository**
```bash
git clone https://github.com/saurabhgayali/runnerkit.git my-runnerkit
cd my-runnerkit
git remote set-url origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### B. Enable GitHub Pages

1. Go to your repository **Settings**
2. Find **Pages** in the left sidebar
3. Set Source to: **Deploy from a branch**
4. Select branch: **main** (or your default)
5. Select folder: **/** (root)
6. Click **Save**

GitHub will generate a URL like:
```
https://<username>.github.io/<repo-name>/
```

### C. Access Bootstrap UI

Navigate to:
```
https://<username>.github.io/<repo-name>/runner/index.html
```

### D. Generate GitHub PAT

1. Go to https://github.com/settings/personal-access-tokens/new
2. **Token name**: `RunnerKit Bootstrap`
3. **Expiration**: 90 days (adjustable)
4. **Repository access**: 
   - Select "Only select repositories"
   - Choose your RunnerKit repository
5. **Permissions**:
   - ✅ **Repository → Contents** (read and write)
   - ✅ **Repository → Actions** (read and write)
   - ✅ **Repository → Metadata** (read)
6. Click **Generate token**
7. **Copy and save** the token (you won't see it again)

### E. Bootstrap the Runtime

1. On the bootstrap page, paste your PAT
2. Enter your repository owner and name
3. Click **Start Bootstrap**
4. Watch the workflow dispatch and status updates
5. The bootstrap workflow will:
   - Check system resources
   - Install `llama.cpp`
   - Download Qwen3.5-2B (1.3 GB)
   - Verify the model
   - Generate a report
6. After ~5-10 minutes, you'll see: ✅ **Bootstrap Complete**

### F. Configure GitHub Pages for Main App

1. Go to repository **Settings → Pages**
2. Change the folder from `/` to point to `www/index.html`
   - **Note**: GitHub Pages doesn't support custom index files, so keep deploying from `/`
   - Instead, manually update `runner/index.html` to redirect to `www/index.html` after bootstrap
3. Or add a `.nojekyll` file to enable serving any file

The main application will now load at:
```
https://<username>.github.io/<repo-name>/www/index.html
```

## Workflow Files Location

Important files for understanding the bootstrap:

- **Bootstrap workflow**: `.github/workflows/bootstrap.yml`
  - Triggered by user action from the bootstrap UI
  - Runs `runner/runtime/bootstrap/bootstrap.sh`
  - Downloads and verifies the model
  - Uploads logs as artifacts

- **Bootstrap UI**: `runner/index.html`
  - Collects GitHub PAT
  - Dispatches bootstrap workflow
  - Polls for completion

- **Main app**: `www/index.html`
  - Chat interface (Phase 3+)
  - Session management
  - Project browser

## Customization

### Change Default Model

To use a different model, edit `.github/workflows/bootstrap.yml`:

```yaml
inputs:
  model_id:
    default: 'mistral/mistral-7b'  # Change this
  quantization:
    default: 'Q5_K_M'              # Change this
```

Then re-run bootstrap.

### Change Initial Context Window

```yaml
inputs:
  context_tokens:
    default: '16384'               # Increase from 8192
```

**Note**: Larger context uses more RAM. Verify available resources first.

### Add Custom Examples

Add Markdown files to `runner/examples/[category]/`:

```markdown
---
title: My Custom Example
category: utilities
---

# My Custom Example

[Your prompt here...]
```

## Troubleshooting

### Bootstrap workflow fails

**Check GitHub Actions logs:**
1. Go to your repository **Actions** tab
2. Find the failed `bootstrap.yml` run
3. Click on the job to see detailed logs
4. Download `bootstrap-logs` artifact

**Common issues:**
- **Insufficient disk/RAM**: Standard runner has 8GB RAM, 14GB disk
  - Model file: ~1.3 GB
  - llama.cpp build: ~500 MB
  - System/runtime: ~2 GB
  - **Total needed**: ~3-4 GB free
- **Network timeout**: Model download failed
  - Check internet connectivity
  - Try re-running the workflow
- **Permission denied**: PAT lacks required scopes
  - Regenerate PAT with correct permissions

### PAT not persisted after refresh

This is intentional for security. If you need to persist the PAT:
1. **Keep the page open** during your session
2. **Don't close the tab** or refresh
3. If you do refresh:
   - Re-enter PAT (browser won't auto-fill)
   - Previous sessions are saved in the repository

### Model inference is slow

The bootstrap model (Qwen3.5-2B) is designed for orchestration, not complex coding:
- 2B parameter model processes ~20-50 tokens/second on CPU
- Use for task interpretation, not long-running inference
- Select a larger model from the Model menu for intensive work

### GitHub Pages not updating

After pushing changes:
1. Wait 1-2 minutes for Pages rebuild
2. Check **Settings → Pages → Build and deployment**
3. Look for recent deployment status
4. Hard refresh your browser (Ctrl+Shift+R or Cmd+Shift+R)

## Security Best Practices

### PAT Management

- ✅ **DO**: Use fine-grained PATs (not classic)
- ✅ **DO**: Restrict PAT to a single repository
- ✅ **DO**: Set short expiration (30-90 days)
- ✅ **DO**: Regenerate periodically
- ❌ **DON'T**: Share your PAT
- ❌ **DON'T**: Commit PAT to repository
- ❌ **DON'T**: Put PAT in URL parameters
- ❌ **DON'T**: Enable PAT persistence in browser storage

### Repository Settings

- ✅ Require branch protection for `main`
- ✅ Enable signed commits
- ✅ Set code review requirements for PRs
- ✅ Monitor GitHub Actions execution
- ✅ Review workflow permissions

### After Bootstrap

If the PAT is compromised:
1. Go to https://github.com/settings/tokens
2. Find your RunnerKit PAT
3. Click **Delete**
4. Generate a new one
5. Update in RunnerKit settings

## Production Considerations

### For Personal Use

The current setup is suitable for:
- Private repository
- Single trusted user
- Development and testing
- Building personal projects

### For Public AI Apps (Phase 10+)

For public-facing applications:
1. Set up a private RunnerKit repository
2. Build a broker service (backend)
3. Public Pages app talks to broker
4. Broker dispatches jobs to private repository
5. See `architecture.md` for public mode details

### Scaling

For larger workloads:
1. Consider self-hosted runners (not GitHub-hosted only)
2. Use GitHub's Linux/Windows/Mac runner pool as needed
3. Configure GPU runners for intensive inference
4. Set up caching for model downloads
5. Plan for GitHub Actions usage quotas

## Updating RunnerKit

To get updates from the main repository:

```bash
# If you forked:
git remote add upstream https://github.com/saurabhgayali/runnerkit.git
git fetch upstream main
git merge upstream/main
git push origin main

# Then re-run bootstrap if needed
```

## Documentation Hierarchy

- **Quick Start**: This file
- **Architecture**: `architecture.md` (system design)
- **Features**: `features.md` (requirements and scope)
- **Roadmap**: `roadmap.md` (implementation phases)
- **Model Selection**: `MODEL.md` (why Qwen3.5-2B)
- **Principles**: `idea.md` (vision and philosophy)

## Support

For issues and questions:
1. Check the **Troubleshooting** section above
2. Review GitHub Actions logs for detailed errors
3. Check **architecture.md** for system constraints
4. Open an issue on the main repository

## Next Steps

✅ **Phase 1**: Bootstrap runtime (you are here)
🔄 **Phase 2**: Chat interface (coming soon)
📚 **Phase 3**: Session persistence (coming soon)
🏗️ **Phase 4+**: Build jobs, examples, public mode...

See `roadmap.md` for the full implementation plan.
