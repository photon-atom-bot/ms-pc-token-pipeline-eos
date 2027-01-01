---
name: ms-pc-token-pipeline-eos
description: Maintain the token-pipeline-eos Microsoft PC Management validator consumer and interpret its upstream validation setup. Use when changing or reviewing its workflow, validator ID, pinned revision, documentation, or reported results.
---

# Microsoft PC token pipeline EOS consumer

This repository delegates one validation to the upstream reusable suite; it is a consumer, not the source implementation. The README describes the `token-pipeline-eos` case: with fake backend and tokenizer, the fixed scenario expects token IDs `2, 3, 4` and exactly three calls, demonstrating termination at EOS without an extra backend call. These are documented test expectations, not evidence of real-model or hardware behavior.

## Workflow

1. Read the repository README and inspect the current `.github/workflows/validate-upstream.yml` before editing. Confirm the configured `validator_id` and upstream revision from the files; do not rely on memory or assume the documented values have not changed.
2. Keep changes within the consumer’s delegation, workflow pins, and relevant documentation. Do not copy or modify upstream implementation as though it lives here.
3. When intentionally upgrading the upstream suite/source revision, update the revision pins together and check that the workflow and README agree. Preserve the single validator identity unless the requested change specifically calls for otherwise.
4. Match verification to the request. For syntax-only or static-check tasks, inspect the diff and use available YAML/Markdown or other static validation; do not claim the validator ran. For behavior-validation requests, use the documented upstream invocation only when appropriate and report the actual result. The README notes a .NET SDK 10 requirement and a compilation blocker from malformed `InferenceTests.cs`; surface that limitation rather than treating it as a consumer failure or silently changing upstream code.

## Boundaries and safe reporting

- Do not claim fake-based checks establish behavior with a real tokenizer, ONNX backend, or generation quality. Distinguish workflow configuration/static checks from executed upstream tests, and identify the evidence (files inspected, command or CI run, and result).
- Do not launch expensive benchmarks or workloads that could affect hardware unless explicitly asked; this consumer’s documented validation is not a benchmark.
- Report relevant limitations and blockers explicitly. Do not conceal or re-label upstream failures as successes.
- Avoid unrelated changes, invented commands/APIs, and claims unsupported by the current repository files or actual verification.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
