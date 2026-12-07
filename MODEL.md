# RunnerKit default model decision

## Selected baseline

| Setting | Decision |
|---|---|
| Model | Qwen3.5-2B Instruct (`Qwen/Qwen3.5-2B`) |
| Quantization | GGUF `Q4_K_M` |
| Approximate model file | 1.3 GB |
| Runtime | `llama.cpp` |
| Execution | CPU-only |
| Initial context | 8,192 tokens |
| Upstream licence | Apache-2.0 |

## Why this model

A 2B model in Q4 quantization is a practical balance for the first-run
bootstrap on a standard private GitHub-hosted runner. It is materially
smaller than 4B+ models while retaining a useful instruction-following
and tool-oriented feature set. A sub-1B model would reduce download and
RAM further but is a weaker choice for interpreting multi-part requests
and producing structured plans. A 4B model is a possible later upgrade,
but it consumes more memory and CPU time while the runner also needs to
run project tools.

## Intended use

Use it for bootstrap, short chat turns, instruction classification,
structured plans, basic tool-routing proposals, summaries, and
checkpoint drafting. Do not treat it as a strong coding agent. Larger
software tasks should prompt the user to select or install a larger model.

## Runtime and safety requirements

- Use `llama.cpp` CPU backend; first-run must not require GPU, CUDA, or
  Ollama.
- Begin with an 8K context and bounded generation length.
- Verify model source, revision, licence, checksum, tokenizer, and chat
  template before loading.
- Pin a tested `llama.cpp` build after compatibility tests.
- Measure peak RAM, disk, startup, and inference time on the actual
  runner. Do not publish unmeasured speed or memory claims.
- Inspect available resources before downloading. The model file size is
  not the total runtime memory requirement.
- Validate every model output against application schemas. All workflow
  dispatch, permissions, tool allowlists, and shell execution controls
  remain deterministic application code.
- Do not place model weights in the repository or commit them to project
  history. Expect a fresh runner to download them again unless an
  explicitly configured cache is available.

## References

- Upstream model: https://huggingface.co/Qwen/Qwen3.5-2B
- GGUF quantization file metadata: https://huggingface.co/Xylolabs/Qwen3.5-2B-GGUF
- GitHub runner specifications: https://docs.github.com/en/actions/reference/runners/github-hosted-runners
