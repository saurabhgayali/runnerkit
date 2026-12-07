# RunnerKit --- Idea

## Summary

RunnerKit is a reusable, browser-operated execution framework built
around GitHub Pages, GitHub REST APIs, and GitHub Actions. It gives
users a chat-driven interface to disposable cloud workstations that can
run lightweight LLMs, install development tools, build applications,
execute scripts, and produce downloadable artifacts.

The repository is intended to be copied and adapted. A user should not
need GitHub CLI, a local Python/Node installation, or a locally running
server to operate RunnerKit.

## Problem

Many AI-assisted development tools require a continuously running
server, paid inference API, local development setup, or a dedicated
cloud VM. GitHub Actions provides disposable cloud compute and GitHub
Pages provides static hosting, but using them together directly is
cumbersome.

RunnerKit packages the orchestration, browser UI, workflows, session
persistence, examples, and documentation into a reusable template.

## Vision

A user opens a web page, connects a GitHub repository with a PAT, and
asks RunnerKit to perform work. A small default LLM bootstraps the
environment and helps interpret instructions. The user can then request
more capable models, tools, runtimes, or project-specific workflows as
needed.

RunnerKit should support both: - Personal, authenticated use for larger
and more flexible tasks. - Public AI-enabled apps that expose only a
narrow, controlled set of operations through a protected broker.

## Primary use cases

### Personal cloud workstation

-   Start a chat session from a phone, tablet, or desktop browser.
-   Ask the default LLM to install a model or runtime.
-   Run Python, Node.js, shell scripts, or supported tools.
-   Inspect, modify, and test Git repositories.
-   Build Windows/Linux releases where suitable runners are available.
-   Save files, chat history, and checkpoints for later continuation.

### Build-Seeds application development

-   Provide a Build-Seeds repository or Markdown specification.
-   Ask RunnerKit to create a project and implement it in phases.
-   Maintain `README.md`, `architecture.md`, `roadmap.md`, and
    `status.md`.
-   Save progress and commit work so a future session can resume.
-   Produce release artifacts and reports.

### Existing repository work

-   Clone a repository through GitHub APIs and runner-side Git
    operations.
-   Inspect its framework and build requirements.
-   Run tests, modify files, and create release packages.
-   Return logs, artifacts, and a temporary preview URL where feasible.

### Public AI-enabled GitHub Pages apps

-   Use RunnerKit as the execution backend for small, constrained AI
    utilities.
-   Example: a public colour-palette app such as Pigmentary.
-   Visitors use the app without seeing or supplying the owner's PAT.
-   A protected backend/broker authenticates, validates, rate-limits,
    and submits jobs to the private execution repository.

## Product principles

1.  **GitHub cloud infrastructure first.** The supported execution
    backend is GitHub-hosted Actions. Self-hosted PC workers are outside
    the initial product scope.
2.  **Browser-only control plane.** All user operations are through
    GitHub Pages and GitHub REST APIs; do not require GitHub CLI.
3.  **Bootstrap with a small model.** First-run installs and verifies
    Qwen3.5-2B Instruct in GGUF Q4_K_M format through `llama.cpp` on CPU.
    The model is approximately 1.3 GB and starts with an 8K context limit.
    It is a bootstrap/orchestration assistant, not the primary model for
    complex autonomous coding.
4.  **Progressive capability.** The default model interprets requests,
    prepares bounded task plans, and can request approved installation
    workflows for larger models and tools. Larger models handle complex
    implementation work when selected by the user.
5.  **Persistence is explicit.** Never rely on a runner's local
    filesystem after a job ends.
6.  **Recoverability.** Every substantial task produces checkpoints and
    status updates.
7.  **Reusable prompts.** Examples are Markdown files that users can
    browse, load, and create through chat.
8.  **Honest limits.** Show resource limits, estimated requirements,
    uncertainty, and billing implications before execution.
9.  **Security by default.** Never expose a PAT to public visitors or
    store it in public frontend code.
10. **Template independence.** Generated projects and user data must be
    kept separate from RunnerKit framework files.

## Non-goals for the initial version

-   A permanently running GPU server.
-   Guaranteed GPU access on every GitHub account.
-   Unlimited free compute or unrestricted public inference.
-   Running arbitrary public user code without isolation and quotas.
-   Replacing dedicated production hosting for always-on web
    applications.
-   Requiring users to install GitHub CLI or developer tools locally.

## Success criteria

A new user can deploy the repository, enter a suitably scoped PAT,
complete bootstrap, browse an example, submit a task, see progress,
retrieve output, and resume a saved session using only a browser.
