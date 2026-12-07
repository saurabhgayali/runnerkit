# RunnerKit --- Roadmap

Implementation should proceed in independently testable phases. Each
phase must leave the repository usable and documented. Do not start
public arbitrary-code execution before the security and broker
requirements are met.

## Phase 0 --- Repository foundation

**Goal:** Make the template understandable and deployable.

-   [ ] Establish repository layout and configuration conventions.
-   [ ] Create GitHub Pages static frontend shell.
-   [ ] Add automated Pages deployment workflow.
-   [ ] Add documentation and example Markdown format.
-   [ ] Add workflow input schemas and versioning.
-   [ ] Document PAT scope and security model.
-   [ ] Confirm no GitHub CLI or local runtime is required.

**Acceptance:** A user can copy the repository, enable Pages, and load
the UI without installing software locally.

## Phase 1 --- Personal-mode authentication and GitHub API

**Goal:** Connect a user's repository securely.

-   [ ] PAT entry and Forget PAT controls.
-   [ ] Keep PAT in memory only by default.
-   [ ] Validate token and repository access.
-   [ ] Validate required permissions for implemented operations.
-   [ ] Implement GitHub REST API client.
-   [ ] Dispatch a simple test workflow.
-   [ ] Poll workflow status and display result.
-   [ ] Add useful error handling for expired or insufficient tokens.

**Acceptance:** From GitHub Pages, a user can authenticate and trigger a
test Actions workflow without GitHub CLI.

## Phase 2 --- Bootstrap runner and default small LLM

**Goal:** Make RunnerKit usable for basic AI tasks.

-   [ ] Create bootstrap workflow.
-   [ ] Detect runner OS, CPU, RAM, and disk.
-   [ ] Install Qwen3.5-2B Instruct (`Qwen/Qwen3.5-2B`) as GGUF
    `Q4_K_M` (approximately 1.3 GB).
-   [ ] Run it with `llama.cpp` CPU backend; do not require GPU/CUDA or
    Ollama for bootstrap.
-   [ ] Set an initial 8,192-token context limit and bounded output size.
-   [ ] Verify checksum, model metadata, chat template, and runtime
    compatibility before loading.
-   [ ] Measure peak RAM, disk use, startup time, and response time on the
    actual hosted runner; record results rather than assuming them.
-   [ ] Verify a short instruction-to-JSON task plan and a basic response.
-   [ ] Return model response and logs.
-   [ ] Record model/runtime versions.
-   [ ] Document fresh-runner and model-download behaviour.
-   [ ] Add cleanup and timeout handling.

**Acceptance:** A user can enter a prompt in Pages and receive a
response from Qwen3.5-2B on a standard CPU GitHub-hosted runner. The job
must pass the configured memory/disk safety checks, validate structured
output, and report measured bootstrap and inference timings. The model is
only accepted as the bootstrap/orchestration model; complex coding
quality is not part of this phase's acceptance.

## Phase 3 --- Chat, sessions, and persistence

**Goal:** Preserve work across disposable runners and browser sessions.

-   [ ] Chat UI and session sidebar.
-   [ ] Generate session IDs.
-   [ ] Store session metadata and chat history.
-   [ ] Add session list, open, rename, and resume.
-   [ ] Persist job records and result references.
-   [ ] Implement checkpoints and verified writes.
-   [ ] Reopen history after re-entering PAT.
-   [ ] Separate chat history from project state.
-   [ ] Add storage adapter interface and GitHub repository
    implementation.

**Acceptance:** A user can close the browser, return later, authenticate
again, and recover a previous session and its saved project state.

## Phase 4 --- Examples library

**Goal:** Make reusable instructions discoverable and editable.

-   [ ] Add example folder categories.
-   [ ] Define Markdown front matter/title/prompt convention.
-   [ ] Build Pages examples browser.
-   [ ] Search, category filter, alphabetical sorting, and preview.
-   [ ] Load an example into chat.
-   [ ] Save a prompt through chat.
-   [ ] Generate a title when the user supplies only prompt text.
-   [ ] Sanitize filenames and resolve collisions.
-   [ ] Add initial examples for public apps, personal apps,
    Build-Seeds, repository modification, releases, and previews.

**Acceptance:** Users can browse examples without PAT, and authenticated
users can save new examples to the repository.

## Phase 5 --- Generic job engine and runtime management

**Goal:** Support useful non-chat execution tasks.

-   [ ] Define versioned job types and schemas.
-   [ ] Implement `run_script`.
-   [ ] Implement `inspect_repository`.
-   [ ] Implement `modify_repository` with branch isolation.
-   [ ] Add Python and Node.js runtime adapters.
-   [ ] Add on-demand model installation beyond the Qwen3.5-2B baseline.
-   [ ] Add model catalogue with licences, quantization, provenance,
    checksums, and measured resource estimates.
-   [ ] Add preflight checks and download/time budgets.
-   [ ] Add cancellation and cleanup.
-   [ ] Add bounded outputs and artifact handling.

**Acceptance:** Users can request supported tasks in natural language
and RunnerKit selects a validated job type rather than executing
arbitrary model-generated workflow definitions.

## Phase 6 --- Build-Seeds and resumable development

**Goal:** Turn specifications into persisted projects.

-   [ ] Accept Build-Seeds URL or Markdown specification.
-   [ ] Parse and summarise specification.
-   [ ] Create project repository or configured workspace.
-   [ ] Implement staged development plan.
-   [ ] Maintain README, architecture, roadmap, and status files.
-   [ ] Save progress after meaningful milestones.
-   [ ] Resume from checkpoint in a fresh job.
-   [ ] Add approval before repository creation, overwrite, merge, or
    release.
-   [ ] Show diffs and test results.

**Acceptance:** A user can ask RunnerKit to build from a Build-Seed, end
the session, and continue later without losing project state.

## Phase 7 --- Build and release workflows

**Goal:** Produce downloadable application builds.

-   [ ] Detect project framework and build instructions.
-   [ ] Add Windows runner workflow.
-   [ ] Add Linux runner workflow where supported.
-   [ ] Generate appropriate portable packages/installers.
-   [ ] Upload artifacts and expose download links.
-   [ ] Record checksums, logs, and retention/expiry.
-   [ ] Support optional code-signing secrets.
-   [ ] Add resource preflight and clear build failure reports.

**Acceptance:** A supported sample application can be built and
downloaded from a browser without local development tools.

## Phase 8 --- Temporary web-app previews

**Goal:** Run suitable repositories temporarily and share a preview URL.

-   [ ] Detect web-app frameworks and start commands.
-   [ ] Add configurable tunnel provider adapter.
-   [ ] Store tunnel credentials only as repository secrets.
-   [ ] Return URL after successful tunnel setup.
-   [ ] Display preview/job lifetime and warnings.
-   [ ] Clean up server and tunnel at job termination.
-   [ ] Document limitations for databases, websockets, uploads, auth
    callbacks, and background services.

**Acceptance:** A supported sample web app can be opened through a
temporary URL while its Actions job is running.

## Phase 9 --- Resource manager and GPU preferences

**Goal:** Make resource selection transparent and safe.

-   [ ] Query available GitHub hosted-runner configurations where APIs
    permit.
-   [ ] Distinguish account eligibility from configured and usable
    hardware.
-   [ ] Add CPU only / Auto / GPU only settings.
-   [ ] Add runtime GPU verification.
-   [ ] Display OS, CPU, memory, disk, GPU, and driver details.
-   [ ] Add model compatibility and resource estimates.
-   [ ] Add job duration, concurrency, artifact, cache, and billing
    warnings.
-   [ ] Require explicit approval before paid runner use.
-   [ ] Implement CPU fallback for Auto mode.

**Acceptance:** RunnerKit reports verified runtime capabilities and
never silently requests paid GPU capacity.

## Phase 10 --- Public AI application mode

**Goal:** Support safe public GitHub Pages apps using private execution
capacity.

-   [ ] Define broker API and deployment guide.
-   [ ] Store GitHub credentials only in broker secrets.
-   [ ] Implement allowlisted workflow dispatch.
-   [ ] Add authentication or abuse-resistant access controls.
-   [ ] Add quotas, rate limits, input/output limits, and concurrency
    controls.
-   [ ] Add result polling/storage.
-   [ ] Add emergency disable and usage dashboard.
-   [ ] Build a Pigmentary-style reference application.
-   [ ] Test that public visitors cannot access PATs, arbitrary
    workflows, private repositories, or unrestricted shell execution.

**Acceptance:** A public app can request only its approved AI operation
through the broker, with no privileged credential exposed in the
browser.

## Phase 11 --- Hardening and template release

**Goal:** Make RunnerKit safe to copy and maintain.

-   [ ] Security review of PAT handling and workflow permissions.
-   [ ] Test malicious prompts, repositories, and dependency scripts.
-   [ ] Test persistence failures and interrupted jobs.
-   [ ] Test rate limits and concurrent requests.
-   [ ] Test fresh install from a clean copied repository.
-   [ ] Add configuration validation and upgrade guide.
-   [ ] Add troubleshooting and known-limits documentation.
-   [ ] Publish a stable template release.

**Acceptance:** A new user can follow the documentation from a clean
copy and complete the personal-mode quick start. Public mode is marked
production-ready only after broker security testing.

## Ongoing requirements

-   Keep GitHub limits and pricing references current.
-   Do not promise a model will fit based on parameter count alone.
-   Treat model memory, download size, and inference speed as estimates
    until measured.
-   Persist progress before runner termination.
-   Keep user projects separate from RunnerKit framework files.
-   Maintain a changelog and update status after each implementation
    phase.
