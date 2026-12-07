---
title: Personal AI Workstation
category: personal-apps
---

# Personal AI Workstation

## Overview

A local development environment powered by RunnerKit, allowing you to:
- Run code in multiple languages (Python, Node.js, Rust, Go, etc.)
- Clone and modify GitHub repositories
- Build and test applications
- Generate and run scripts
- Access checkpoints and session history

## Setup

1. Connect your GitHub PAT in the Bootstrap UI
2. Select your execution preferences (CPU/GPU)
3. Use natural language to request development tasks

## Common tasks

### Python development

```
Create a Python script that analyzes a CSV file and generates a summary report.
```

### Node.js application

```
Build a minimal Express.js API with authentication and database integration.
```

### Repository modification

```
Clone https://github.com/user/repo and add TypeScript support with a build workflow.
```

### Dependency analysis

```
Inspect the dependencies in my project and identify outdated or unused packages.
```

## Tips for effective workflows

- **Be specific**: Describe the problem you're solving
- **Provide context**: Share repository URLs, file contents, or error messages
- **Request checkpoints**: Ask RunnerKit to save progress before long jobs
- **Review before committing**: Always review generated changes before merge
- **Resume sessions**: Return to previous work without losing context

## Persistence

Your work is automatically saved to your repository. RunnerKit maintains:
- Session history and chat transcripts
- Project checkpoints and work-in-progress branches
- Artifacts and build outputs
- Configuration and settings

## Limitations

- GitHub Actions jobs have time limits (default 6 hours)
- Temporary files don't persist between jobs unless explicitly saved
- Very large files may exceed runner storage
- Some features require additional model installation
