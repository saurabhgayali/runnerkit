# RunnerKit

**A browser-operated, GitHub Actions-powered execution environment for
AI-assisted development, automation, and application building.**

RunnerKit is a reusable repository template. Users deploy its interface
with GitHub Pages, connect a GitHub repository using a fine-grained
Personal Access Token (PAT), and operate disposable GitHub-hosted
runners through a chat interface. No GitHub CLI or local development
environment is required on the user's device.

## What RunnerKit is for

RunnerKit has two primary deployment paths:

1.  **Personal RunnerKit** --- a private, PAT-authenticated workspace
    for running small LLMs, building applications from Build-Seeds,
    modifying existing repositories, executing scripts, and producing
    release artifacts.
2.  **Public AI-enabled applications** --- public GitHub Pages frontends
    that use a protected request broker to submit restricted jobs to a
    private RunnerKit execution repository. Public visitors must never
    receive the owner's PAT.

RunnerKit is also intended to support temporary web-app previews,
cross-platform builds, repository analysis, and resumable multi-session
development.

## First-run experience

1.  Copy or fork this repository.
2.  Enable GitHub Pages using the documented deployment workflow.
3.  Open the Pages URL.
4.  Enter a fine-grained PAT for the repository that will run and store
    the user's jobs.
5.  RunnerKit validates the required permissions and triggers a
    bootstrap workflow.
6.  The workflow installs **Qwen3.5-2B Instruct (GGUF Q4_K_M)** using
    `llama.cpp` on a CPU-only GitHub-hosted runner. The quantized model
    download is approximately 1.3 GB.
7.  RunnerKit runs a short smoke test with an 8K-token context and
    verifies that the model responds.
8.  The user can start issuing instructions through chat.

The user's device only needs a modern browser and an internet
connection. GitHub Actions performs execution.

## Core capabilities

-   Browser-only GitHub REST API integration; no GitHub CLI.
-   First-run bootstrap using Qwen3.5-2B Instruct (Q4_K_M) through `llama.cpp`.
-   On-demand installation of additional models and runtimes.
-   Chat sessions, session history, checkpoints, and resumable projects.
-   Prompt/example library made of Markdown files.
-   Build-Seeds-driven project creation and staged implementation.
-   Existing repository inspection, modification, testing, and release
    packaging.
-   Temporary web-app preview links when the application can run in the
    available runner environment and a supported tunnel is configured.
-   CPU/GPU execution preferences with capability checks and safe
    fallback.
-   Resource preflight, execution limits, logs, artifacts, and clear
    failure reporting.

## Default bootstrap model

- **Model:** Qwen3.5-2B Instruct (`Qwen/Qwen3.5-2B`).
- **Format/quantization:** GGUF, `Q4_K_M` (approximately 1.3 GB).
- **Runtime:** `llama.cpp`, CPU backend.
- **Initial context limit:** 8,192 tokens; do not use the model's full
  advertised context by default.
- **License:** Apache-2.0 for the upstream model; verify the selected
  GGUF conversion's provenance and metadata before downloading.

This is the bootstrap/orchestration model, not a promise of strong
software-engineering performance. It handles short instruction
interpretation, structured task plans, summaries, and simple tool
routing. Complex coding, long-context analysis, and large repository
changes should use a larger model selected by the user. Tool calls must
be validated by deterministic RunnerKit code; the model never grants
itself permissions or executes unrestricted commands.

## Important constraints

GitHub Actions runners are temporary. Files, installed models, and
running servers disappear when a job ends unless explicitly persisted.
RunnerKit must checkpoint work to a repository or configured storage
before a job finishes.

Standard GitHub-hosted runners are generally CPU-only. GPU execution is
conditional on the user's GitHub account, organization, runner
configuration, and current GitHub offering. RunnerKit must verify actual
runtime hardware and must not promise GPU access based only on an
account plan.

GitHub Actions is not a permanent hosting service. Temporary preview
URLs work only while the runner and tunnel remain active. Long-running
public applications need a separately hosted service.

GitHub usage quotas, concurrent-job limits, job time limits, artifact
retention, cache limits, API rate limits, and billing vary by plan and
may change. RunnerKit must retrieve or document current limits rather
than hardcode assumptions.

## Documentation

-   `idea.md` --- vision and problem statement
-   `features.md` --- functional requirements
-   `architecture.md` --- system architecture and security
-   `roadmap.md` --- implementation phases and acceptance criteria

## Project principle

**Clone, deploy, connect, and start building.** Keep the user experience
simple while making execution, persistence, resource limits, and
security explicit.
