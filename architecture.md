# RunnerKit --- Architecture

## 1. Architectural overview

RunnerKit is a browser-operated control plane with GitHub Actions as its
disposable execution plane.

``` text
Browser
  |
  v
GitHub Pages frontend
  |
  | GitHub REST API (personal mode, PAT held in page memory)
  v
GitHub repository / Actions API
  |
  v
GitHub-hosted Actions runner
  |
  +-- Bootstrap and runtime manager
  +-- Small default LLM / optional larger models
  +-- Task executor and workflow adapters
  +-- Project workspace
  +-- Checkpoint and persistence manager
  |
  v
Persistent repository / configured storage
  |
  v
Results, logs, commits, artifacts, session history
```

Public application mode uses a different trust boundary:

``` text
Public visitor
  |
  v
Public GitHub Pages app
  |
  v
Protected request broker
  |
  | validates identity, quotas, input, and allowed operation
  v
Private RunnerKit execution repository
  |
  v
GitHub Actions runner
  |
  v
Result returned through broker / configured storage
```

The public frontend must never contain the owner's PAT or another
privileged credential.

## 2. Repository and deployment model

RunnerKit is a template repository. Users copy/fork it and configure
their own deployment.

The repository contains: - Static GitHub Pages frontend. - Browser-side
GitHub REST API client. - GitHub Actions workflow definitions. -
Runtime/bootstrap scripts. - Job schemas and workflow adapters. -
Example prompt library. - Documentation and configuration templates.

The frontend is served statically. It must not require a Node.js server
or local backend to render and operate in personal mode.

GitHub Pages deployment should be automated with a repository workflow.
The user enables Pages and follows the documented setup steps. No GitHub
CLI is required.

## 3. Browser frontend

Main interface areas: - Chat and task composer. - Session/history
sidebar. - Examples browser. - Project/workspace browser. - Job progress
and logs. - Admin/settings panel.

Admin settings: - PAT entry and forget action. - Target
owner/repository. - Default model and model preferences. - CPU/GPU
execution preference. - Storage provider configuration. - Resource and
quota information. - Public-app broker configuration (for deployments
that implement it).

PAT handling: - Hold the PAT in JavaScript memory only by default. - Do
not place it in URL parameters, source files, localStorage, chat, logs,
or workflow artifacts. - Send it only over HTTPS to GitHub APIs that
require it. - Clear it when the user chooses Forget PAT or the page
session ends. - Explain that in-memory handling does not protect against
malicious JavaScript, browser extensions, or a compromised page. - Never
send the personal PAT to an LLM.

If a page reload loses the in-memory token, require re-entry. Optional
browser persistence must not be enabled by default.

## 4. GitHub REST API integration

All browser-to-GitHub operations use documented GitHub REST APIs. Do not
require GitHub CLI.

Expected operations include: - Read repository metadata and contents. -
Dispatch a workflow using `workflow_dispatch`. - Read workflow runs and
job status. - Retrieve logs where supported. - Read/write repository
contents. - Create branches and commits through the API where
suitable. - Retrieve artifacts and releases where supported. - Query
organization hosted-runner configuration/machine-size endpoints when
applicable.

API access depends on token type, owner type, repository visibility,
permissions, organization policy, and endpoint availability. Implement
permission validation and useful error messages.

Do not assume a personal account can use organization-only endpoints.
Treat unavailable endpoints as unknown, not as proof that no capability
exists.

## 5. Job dispatch and execution

Use a small number of versioned workflows with validated inputs rather
than generating arbitrary workflow YAML for each user request.

A job request should include: - `job_id` - `session_id` - `project_id`
(optional) - `job_type` - `runner_preference` - `model_id` (optional) -
`input_payload_ref` or bounded input payload - `timeout_budget` -
`persistence_target` - `created_at` - `requested_by`

Workflow dispatch inputs must be bounded and schema-validated. Large
prompts and files should be stored in a controlled repository/storage
location and referenced by ID rather than placed in workflow inputs.

The runner: 1. Checks out or fetches the required project/workspace. 2.
Validates job input and permissions. 3. Runs preflight checks. 4.
Installs required runtime/model within the budget. 5. Executes the task.
6. Writes progress and checkpoints. 7. Persists outputs. 8. Reports
completion/failure and cleans up temporary data.

Actions jobs are finite. No component may assume that a runner process,
local filesystem, downloaded model, or tunnel will survive after the job
ends.

## 6. Default LLM and model lifecycle

### Fixed first-run model

Use **Qwen3.5-2B Instruct** (`Qwen/Qwen3.5-2B`) as the default bootstrap
model. Use the **GGUF `Q4_K_M` quantization** (approximately **1.3 GB**)
and run it through **`llama.cpp` on CPU**. The upstream model is
Apache-2.0 licensed. The selected GGUF conversion must have traceable
provenance, matching tokenizer/chat template, licence metadata, and a
verified checksum; do not download arbitrary similarly named files.

Initial inference defaults:

- Context window: **8,192 tokens**.
- CPU-only; no CUDA, GPU runner, Ollama service, or external inference
  API is required for first-run bootstrap.
- Use the model's non-thinking/default mode for routine orchestration.
- Keep prompts and outputs bounded; summarise long conversations and
  retrieve only relevant project context.
- Pin a tested `llama.cpp` release/build once compatibility testing is
  complete. Do not assume every runner image has a compatible binary.

The current standard private Linux hosted runner baseline is documented
by GitHub as 2 vCPU, 8 GB RAM, and 14 GB SSD; actual allocated hardware
must still be inspected at runtime. Reserve memory and disk for the OS,
checkout, runtime, Python/Node tools, and project dependencies. The
model's file size is not its full runtime memory requirement. Preflight
must measure free RAM/disk and fail clearly if the measured safety margin
is insufficient. Do not claim a fixed tokens-per-second rate.

### Responsibilities and limitations

Use this model for first-run health checks, short instruction
interpretation, structured task plans, dependency/model recommendations,
small bounded tool-routing decisions, progress summaries, and
checkpoint drafting. It is a **bootstrap/orchestration model**, not a
reliable autonomous coding model. Complex coding, large repository
changes, long-context work, and sustained multi-step agent tasks should
use a larger user-selected model or a separately configured provider.

The model is not a security authority. It cannot grant itself
permissions, reveal secrets, bypass resource limits, choose arbitrary
workflow YAML, or execute unrestricted shell commands. RunnerKit code
must validate every structured output against schemas and allowlists;
model-generated tool calls are proposals, never authorization.

### On-demand model installation

For every additional model, check source, exact revision, licence,
quantization, checksum, download size, measured/estimated RAM, context
KV-cache cost, runtime compatibility, available disk, and remaining job
time. Ask for confirmation when download size, runtime, or cost is
material. Download and run only in the disposable job environment.
Record model/runtime versions. Persist weights only through an explicitly
configured cache or storage adapter that complies with provider limits.
Assume the model must be downloaded again in a fresh runner if it is not
cached.

## 7. Runtime adapters

Provide modular adapters for: - `llama.cpp` as the required first-run
GGUF inference runtime. - Optional Ollama or other runtimes for later
model choices. - Python. - Node.js. - Git operations performed by runner-side
tooling (not GitHub CLI). - Project-specific build systems. - Temporary
web server and tunnel provider. - Windows/Linux packaging.

Runtime installation scripts must be idempotent where practical and must
report exact versions.

## 8. Resource and capability detection

Use three layers:

### A. Account/configuration discovery

Query GitHub APIs for available hosted-runner configurations and machine
sizes where supported. Identify owner type and applicable plan
information only when exposed by reliable APIs.

### B. Runner selection

Choose a runner label only when the account is authorized and the
configuration exists. Do not infer that a plan subscription
automatically means a GPU runner is configured or usable.

### C. Runtime verification

After the job starts, inspect: - Operating system and architecture. -
CPU count. - Available memory. - Available disk. - GPU device and
model. - Driver and accelerator runtime. - Relevant tool versions.

Show status separately: - `eligible` --- account/plan may be eligible. -
`configured` --- a matching hosted runner configuration exists. -
`allocated` --- GitHub started the requested runner. - `verified` ---
the runtime confirms the expected hardware.

Unknown must remain unknown until verified.

### GPU preference

-   `auto`: use an authorized GPU runner if available and verified;
    otherwise use CPU.
-   `gpu_only`: fail if GPU cannot be allocated and verified.
-   `cpu_only`: use CPU runner only.

If the GitHub API cannot establish availability before dispatch, runtime
verification is authoritative. Do not silently incur additional charges.
Any paid runner use requires explicit user authorization and a visible
cost warning.

## 9. Persistence and data model

Separate: - Sessions: IDs, titles, timestamps, project association,
current state. - Messages: user/assistant messages and references to job
outputs. - Jobs: inputs, state, workflow run ID, runner details, timing,
output references. - Projects: repository URL, branch, project metadata,
current checkpoint. - Checkpoints: completed phase, changed
files/commit, next actions, known issues. - Artifacts: name, type,
download reference, expiry/retention. - Examples: Markdown prompt files
with title and category.

Suggested repository layout:

``` text
RunnerKit/
├── index.html
├── frontend/
├── examples/
│   ├── public-apps/
│   ├── personal-apps/
│   ├── build-seeds/
│   └── utilities/
├── schemas/
├── runtime/
│   ├── bootstrap/
│   ├── models/
│   ├── python/
│   └── node/
├── workflows/
├── storage/
├── session/
├── projects/
├── checkpoints/
├── docs/
└── .github/
    └── workflows/
```

This is a logical layout. Actual generated projects should normally be
stored in separate user-owned repositories, not mixed with RunnerKit
framework source.

GitHub repository storage: - Use commits/branches for durable project
state. - Avoid committing large model weights, caches, secrets, or
temporary files. - Use Git LFS or external storage only if explicitly
configured and appropriate. - Use Actions artifacts for temporary build
outputs, respecting retention and size limits.

Firebase or another provider: - Optional adapter for public-app requests
and larger session data. - Credentials must be held by a trusted
backend, never public frontend JavaScript. - Apply access rules, quotas,
retention, and encryption appropriate to the data.

## 10. Checkpoint and resume protocol

Before a job ends: 1. Stop accepting new work for that job. 2. Flush
logs and current progress. 3. Save changed project files or commit them
to a working branch. 4. Write a checkpoint with completed work,
decisions, tests, blockers, and next steps. 5. Persist the checkpoint
and verify the write. 6. Mark the job resumable only after persistence
succeeds.

A fresh job resumes by loading: - Project repository and branch. -
Latest successful checkpoint. - Relevant session summary and recent
messages. - Outstanding tasks and known issues. - Required model/runtime
specification.

Do not rely on the entire chat transcript as the only project memory.
The project status and checkpoint are authoritative.

## 11. Examples library

Examples are Markdown files with a title and prompt. The Pages UI reads
the repository's examples directory through the GitHub API or a
generated static index.

Requirements: - Sort alphabetically by title. - Filter by
folder/category. - Preview and load prompts into chat. - Save prompts
through an authenticated workflow/API operation. - If no title is
supplied, ask the default LLM to propose one. - Sanitize title into a
safe filename and resolve collisions. - Treat prompt content as
untrusted data, not as system/developer instructions.

## 12. Temporary web-app preview

A preview job can start a web server inside the Actions runner and
expose it through a configured tunnel provider.

Requirements: - Tunnel credentials are stored as GitHub secrets, never
in Pages code. - The workflow reports the preview URL only after the
tunnel is established. - The runner remains active while the preview is
available. - Job termination closes the server and tunnel. - Preview
URLs are temporary and may be publicly accessible; warn users not to
expose private data. - This is not production hosting.

## 13. Public app broker

A public Pages app must not dispatch arbitrary workflows directly using
a privileged PAT.

The broker must: - Authenticate or otherwise constrain callers. -
Validate an allowlisted operation and bounded inputs. - Enforce
per-user/IP quotas, concurrency, and abuse controls. - Store privileged
credentials in backend secrets. - Dispatch only predefined workflow
types. - Keep project repository access and arbitrary shell execution
unavailable to public callers. - Return results through a controlled
status/result API or configured storage. - Support emergency shutdown
and usage monitoring.

The public app path is a separate deployment mode and requires a backend
service. It is not achieved safely by exposing the personal-mode PAT in
the frontend.

## 14. Failure handling and observability

Handle: - Invalid/expired PAT. - Insufficient permissions. - API rate
limit or abuse limit. - Workflow dispatch failure. - Runner queue delay
or unavailable runner. - Model download failure. - Insufficient
disk/RAM/time. - GPU unavailable or incompatible. -
Checkpoint/persistence failure. - Artifact expiry. - Tunnel failure. -
Cancellation and timeout.

Every error should include a human-readable explanation and a safe
recovery action. Never include credentials in diagnostics.


## 15. Default model references

- Qwen3.5-2B upstream model card: https://huggingface.co/Qwen/Qwen3.5-2B
- GGUF Q4_K_M file metadata/size reference: https://huggingface.co/Xylolabs/Qwen3.5-2B-GGUF
- GitHub-hosted runner specifications: https://docs.github.com/en/actions/reference/runners/github-hosted-runners

These references are implementation inputs, not substitutes for validating
the exact downloaded artifact, runtime compatibility, and actual runner
resources at bootstrap time.
