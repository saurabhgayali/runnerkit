# RunnerKit Directory Structure

## Overview

The RunnerKit repository is organized to separate the **bootstrap/runner layer** from the **application layer**. This keeps the project clean and allows users to understand the initial setup flow.

```
runnerkit/
├── runner/                    # Bootstrap layer (GitHub Pages → runner/index.html)
│   ├── index.html            # First-run bootstrap UI and authentication
│   ├── frontend/             # Bootstrap frontend components
│   ├── examples/             # Reusable prompt library
│   │   ├── build-seeds/      # Build-Seed specifications
│   │   ├── personal-apps/    # Personal workspace examples
│   │   ├── public-apps/      # Public AI app examples
│   │   └── utilities/        # Utility task examples
│   ├── runtime/              # Execution runtime components
│   │   ├── bootstrap/        # Bootstrap scripts and automation
│   │   ├── models/           # Model management scripts
│   │   ├── python/           # Python runtime adapter
│   │   └── node/             # Node.js runtime adapter
│   ├── workflows/            # Job execution and task workflows
│   ├── schemas/              # JSON schemas for job types and inputs
│   └── .github/workflows/    # GitHub Actions workflow definitions
│       └── bootstrap.yml     # Bootstrap runtime installer
│
├── www/                       # Application layer (GitHub Pages → www/index.html after bootstrap)
│   ├── index.html            # Main application UI
│   ├── frontend/             # Application frontend components
│   ├── styles/               # CSS and theming
│   └── js/                   # Application JavaScript
│
├── ai-seeds/                 # (Optional) Moved build seeds after implementation
│   └── [archived seed files]
│
├── docs/                     # Additional documentation
├── .github/
│   ├── workflows/            # GitHub Actions workflows
│   │   ├── bootstrap.yml     # Bootstrap runtime
│   │   ├── pages.yml         # GitHub Pages deployment
│   │   └── ...
│   └── ISSUE_TEMPLATE/       # Issue templates
│
├── schemas/                  # Shared JSON schemas
├── templates/                # Configuration templates
├── README.md                 # Project overview
├── architecture.md           # System architecture
├── features.md               # Feature requirements
├── roadmap.md                # Implementation phases
├── MODEL.md                  # Model selection rationale
└── idea.md                   # Vision and principles
```

## Folder Descriptions

### `/runner` — Bootstrap Layer

The runner folder contains everything needed for the first-run experience and initial setup. Users point GitHub Pages to `runner/index.html`.

- **`index.html`**: First-run bootstrap UI
  - GitHub PAT entry and validation
  - Repository configuration
  - Workflow dispatch and status polling
  - Redirect to main app after successful bootstrap

- **`frontend/`**: Bootstrap UI components and utilities

- **`examples/`**: Reusable prompt library
  - Browse without PAT (public repo)
  - Load into chat
  - Save new examples through authenticated workflow
  - Markdown front matter format

- **`runtime/`**: Execution environment setup
  - `bootstrap/`: Bootstrap scripts (bash, Python)
  - `models/`: Model selection and installation
  - `python/`, `node/`: Language runtime adapters

- **`workflows/`**: Job execution workflows (reference/templates)

- **`schemas/`**: JSON schemas for validation
  - Job input schemas
  - Workflow dispatch parameters
  - Response validation

### `/www` — Application Layer

After successful bootstrap, users redirect GitHub Pages to `www/index.html`. This is the main application interface.

- **`index.html`**: Main chat and control interface
  - Chat UI
  - Session sidebar
  - Examples browser
  - Project/workspace manager
  - Admin settings

- **`frontend/`**: React/Vue/Svelte components (Phase 3+)

- **`js/`, `styles/`**: Application code and styling

### `/ai-seeds` — Archive Folder

Optional folder for archiving build seeds after implementation, keeping the project root cleaner.

## Deployment Flow

### First-run (Bootstrap Phase)

```
1. User copies repository
2. Enables GitHub Pages
3. Points Pages to `runner/index.html`
4. Enters GitHub PAT
5. Enters target repository (owner/name)
6. Clicks "Start Bootstrap"
7. Bootstrap workflow is dispatched
8. Status is polled and displayed
9. After success → redirect to `www/index.html`
```

### Post-bootstrap (Main Application)

```
1. User redirects GitHub Pages to `www/index.html`
2. Main application loads
3. Retrieves PAT and repo config from session
4. Initializes chat interface
5. Loads examples and session history
6. Ready for tasks
```

## Configuration Files

### `.github/workflows/bootstrap.yml`
Triggered by the bootstrap UI when the user clicks "Start Bootstrap". Installs and verifies the Qwen3.5-2B model.

### `runner/runtime/bootstrap/bootstrap.sh`
Main bootstrap script executed by the GitHub Actions workflow. Checks resources, downloads model, verifies runtime.

## File Organization Principles

1. **Separation of concerns**: Bootstrap logic in `/runner`, application in `/www`
2. **Keep root clean**: Core project docs at root level, examples in subdirectories
3. **Modular runtime**: Each language/runtime has its own adapter
4. **Schema-driven validation**: All inputs validated against JSON schemas
5. **Persistence-aware**: Design for runner termination; explicitly save work

## Adding New Components

### New Example Type
1. Create Markdown file in `runner/examples/[category]/`
2. Follow front matter format (title, category)
3. Submit PR or save through chat interface

### New Runtime Adapter
1. Create folder in `runner/runtime/[language-or-tool]/`
2. Add setup scripts (install, verify, cleanup)
3. Add schema in `runner/schemas/`
4. Document in architecture.md

### New Workflow Job
1. Create workflow template in `runner/workflows/`
2. Define schema in `runner/schemas/`
3. Add dispatch logic to main application
4. Document in features.md

## Security Considerations

- **Never commit secrets**: PAT stored in browser memory only
- **GitHub Pages is public**: Don't put sensitive data in HTML/CSS/JS
- **Workflow permissions**: Use minimal required permissions
- **Input validation**: All user input validated against schemas
- **Artifact expiry**: Set appropriate retention on job artifacts

## Migration from Bootstrap to Production

After bootstrap completes and application is functional:

1. Move build seeds to `/ai-seeds` if keeping them
2. Keep `/runner` as-is for first-time users
3. Update GitHub Pages to point to `/www/index.html`
4. Document setup path for new users

This keeps the codebase clean while maintaining the full first-run experience.
