# RunnerKit --- Features

This document defines the functional scope. Features should be
implemented in phases; later phases must not be represented as available
until tested.

## 1. First-run setup and bootstrap

-   GitHub Pages is the primary user interface.
-   Provide a first-run setup screen explaining required GitHub
    permissions.
-   Accept a fine-grained PAT in memory for personal mode.
-   Do not write the PAT into source files, public configuration, chat
    history, logs, artifacts, or repository contents.
-   Validate repository access and required permissions through GitHub
    REST APIs.
-   Trigger a bootstrap workflow using the authenticated GitHub API.
-   Install and verify a small default LLM on a standard CPU runner.
-   Display bootstrap stages, logs, errors, and completion status.
-   Provide a clear way to forget the PAT from the page's in-memory
    state.
-   If the page reloads and the PAT was not persisted, ask the user to
    enter it again.

Required permissions should be minimal and documented. Typical needs may
include repository metadata read, Actions workflow dispatch/read, and
contents read/write for the selected repository. Exact permissions must
be validated against the actual API operations implemented.

## 2. Chat and session interface

-   Chat interface for natural-language instructions.
-   Session list and session history panel.
-   Create, rename, archive, and resume sessions.
-   Generate session IDs dynamically.
-   Display job state: queued, starting, running, checkpointing,
    completed, failed, cancelled.
-   Show concise progress updates and expandable logs.
-   Support multiple jobs while respecting account concurrency limits.
-   Allow users to reopen a session from a different device after
    authenticating again.
-   Distinguish chat history from authoritative project files and
    checkpoints.

## 3. Examples library

Examples are Markdown files stored in the repository and browsable
through GitHub Pages.

Suggested structure:

``` text
examples/
├── public-apps/
│   ├── pigmentary.md
│   └── text-to-svg.md
├── personal-apps/
│   ├── personal-ai-workstation.md
│   └── research-assistant.md
├── build-seeds/
│   ├── build-from-seed.md
│   └── modify-existing-app.md
└── utilities/
    ├── windows-release.md
    └── temporary-webapp.md
```

Each example contains a title and a reusable prompt. Front matter is
recommended:

``` markdown
---
title: Pigmentary
---

# Prompt

Create a public AI-enabled colour palette application...
```

Requirements: - Browse examples without PAT where the repository is
public. - Search and sort alphabetically by title. - Filter by
category. - Preview the full prompt. - Load a prompt into chat for
editing or execution. - Save a prompt through chat into the appropriate
examples folder. - If the user supplies only prompt text, the LLM
proposes a concise title. - Check for duplicate or conflicting filenames
before saving. - Use a deterministic filename derived from the title;
handle collisions safely. - Saving requires authenticated write
access. - Validate and escape Markdown/front matter content; do not
treat example content as trusted system instructions.

## 4. Default LLM and model management

-   **Required first-run model:** `Qwen/Qwen3.5-2B` Instruct, GGUF
    `Q4_K_M` quantization, approximately 1.3 GB download.
-   **Required initial runtime:** `llama.cpp` CPU backend. Do not require
    Ollama, CUDA, GPU access, or a hosted inference API for bootstrap.
-   **Initial context limit:** 8,192 tokens. Do not default to the model's
    maximum advertised context; expose a configurable limit only after
    memory testing.
-   **Role:** bootstrap assistant, short instruction interpreter,
    structured task planner, progress summarizer, and simple tool router.
-   It may explain dependencies and prepare installation plans, but all
    workflow selection, permission checks, and tool argument validation
    must be deterministic RunnerKit code.
-   The default model is not expected to autonomously implement large
    software projects reliably. Users can request/select a larger model
    for complex coding, long-context analysis, or multi-file changes.
-   Model catalogue records model name, source, licence, exact quantization,
    approximate download size, measured peak RAM, runtime compatibility,
    and known limitations. Verify model provenance and checksums.
-   Show that estimates are approximate and hardware-dependent.
-   Download models only within available disk and time budgets.
-   Cache only where GitHub cache rules and size limits make it
    practical.
-   Do not assume models persist between jobs.
-   Provide model selection per job or project.
-   Provide cancellation and cleanup for large downloads.
-   Never let model-generated instructions bypass workflow security
    controls.

## 5. Job types

Initial job types: - `bootstrap_runtime` - `run_llm_task` -
`run_script` - `inspect_repository` - `modify_repository` -
`build_release` - `run_webapp_preview` - `process_build_seed` -
`save_example` - `checkpoint_project` - `resume_project`

Each job has a validated schema, declared permissions, resource limits,
timeout, inputs, outputs, and cancellation behaviour.

## 6. Build-Seeds development workflow

-   Accept a Build-Seeds URL, repository path, or supplied Markdown
    specification.
-   Fetch and inspect the specification.
-   Summarise scope and identify missing prerequisites.
-   Create a separate project repository or a configured project
    workspace.
-   Implement in manageable phases.
-   Maintain `README.md`, `architecture.md`, `roadmap.md`, and
    `status.md`.
-   Record decisions, completed tasks, known issues, tests, and next
    actions.
-   Checkpoint after meaningful milestones and before runner
    termination.
-   Resume from persisted project state in a fresh Actions job.
-   Do not claim work is saved until the persistence operation succeeds.
-   Support explicit approval for creating repositories, overwriting
    files, publishing releases, and destructive changes.

## 7. Existing repository workflow

-   Accept a repository URL and requested task.
-   Inspect project structure and build instructions.
-   Identify framework, language, dependencies, build targets, and
    required secrets.
-   Ask for missing essential information rather than guessing.
-   Install dependencies in a disposable runner.
-   Run tests and builds.
-   Make changes on a dedicated branch by default.
-   Show a diff/summary before merging or modifying protected branches.
-   Commit and push only with user-authorized permissions.
-   Return logs and generated artifacts.

## 8. Release building

-   Support Windows and Linux builds where compatible GitHub-hosted
    runner images exist.
-   Detect project framework and build tooling.
-   Generate appropriate artifacts such as EXE, MSI, ZIP, AppImage, or
    other supported formats.
-   Do not promise an installer format unless the project supports it.
-   Preserve build logs and checksums.
-   Upload artifacts and display expiry/retention information.
-   Code signing is optional and requires user-supplied secrets; never
    invent signing credentials.

## 9. Temporary web-app preview

-   Inspect whether the repository is a web application and identify its
    start command.
-   Start the application on the runner.
-   Use an explicitly configured tunnel provider to expose a temporary
    URL.
-   Return URL, expiry expectations, and job status.
-   Keep the tunnel alive only while the job is running.
-   Stop services and revoke/terminate tunnels when the job ends.
-   Warn that databases, background services, authentication callbacks,
    websockets, file uploads, and external APIs may need extra
    configuration.
-   Do not present a temporary preview as production hosting.

## 10. Resource and capability manager

-   Detect the selected GitHub account/repository context.
-   Query GitHub APIs for runner configurations and machine sizes where
    supported and authorized.
-   Distinguish `eligible`, `configured`, `available`, and
    `verified-at-runtime`.
-   At runtime, inspect OS, CPU, memory, disk, GPU device, driver, and
    relevant accelerator libraries.
-   Display known plan limits, runner labels, job duration limits,
    concurrency, artifact/cache constraints, and billing implications.
-   Prefer current API data and official documentation over hardcoded
    plan assumptions.
-   Mark uncertain values as unknown and provide a verification path.
-   Perform preflight estimates before downloading large models or
    dependencies.

### CPU/GPU preferences

Admin setting: - **Auto:** use GPU if a compatible GPU runner is
available and authorized; otherwise CPU. - **GPU only:** fail clearly if
a compatible GPU cannot be allocated or verified. - **CPU only:** never
request GPU hardware.

If GPU availability cannot be determined before dispatch, attempt only a
permitted runtime verification path. Do not silently select a paid
runner. Require explicit user approval for additional charges. If a GPU
job fails due to hardware or memory constraints, follow the configured
fallback policy.

## 11. Storage and persistence

Pluggable storage adapters: - GitHub repository storage for sessions,
checkpoints, project files, and examples. - Firebase or another external
storage provider for public-app workloads or larger session stores. -
GitHub Actions artifacts for temporary outputs and logs, subject to
retention limits.

Requirements: - Store session metadata separately from full chat
transcripts. - Store project files separately from chat history. -
Persist checkpoints before job termination. - Use atomic or recoverable
writes where possible. - Avoid committing secrets, model weights,
temporary caches, or huge generated files. - Support retention and
cleanup policies. - Provide export/import of session metadata and
project state.

## 12. Public application mode

-   Public GitHub Pages frontend must not contain a PAT or privileged
    GitHub credential.
-   A protected backend/broker authenticates requests to the private
    RunnerKit repository.
-   Broker enforces allowed operations, quotas, rate limits, input size,
    output size, and concurrency.
-   Only pre-approved workflows and parameters can be submitted.
-   Public users cannot request arbitrary shell commands or unrestricted
    repository access.
-   Add abuse detection, request logging without secrets, and emergency
    disable controls.
-   Document that GitHub Actions free quotas are finite and public
    traffic can exhaust them.
-   Public app mode is not complete until a secure broker is implemented
    and tested.

## 13. Security

-   Treat repository contents, Build-Seeds, examples, prompts, model
    outputs, and downloaded scripts as untrusted input.
-   Never expose PATs to public visitors or generated client-side
    bundles.
-   Keep credentials in memory where possible; do not use localStorage
    for PATs.
-   Explain that browser memory does not protect against malicious
    scripts, browser extensions, or compromised dependencies.
-   Recommend a dedicated fine-grained PAT restricted to one repository.
-   Never print secrets in logs or return them in workflow outputs.
-   Use least-privilege workflow permissions.
-   Separate untrusted code execution from jobs holding secrets.
-   Require approval for destructive operations and privileged actions.
-   Use branch isolation and reviewable diffs for repository
    modifications.
-   Provide token revocation guidance.

## 14. User-facing transparency

Before a job starts, show: - Requested operation and selected
workflow. - Runner OS and class. - CPU/RAM/disk/GPU availability or
uncertainty. - Estimated model/dependency download size. - Maximum job
duration and relevant account limits. - Expected persistence
destination. - Whether additional charges may apply. - Security
implications for untrusted repositories.

After a job, show: - Actual runner details and verified hardware. -
Duration and resource observations where measurable. - Files changed or
created. - Commit/branch/repository destination. - Artifact links and
retention. - Errors, warnings, and next steps.
