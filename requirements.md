# Multimodal Agent Builder — Requirements


> **IMMUTABLE BASELINE** — Do not rewrite this document.
> Policy: `Structure/spec-immutability/` · Enforce: `python3 Structure/spec-immutability/scripts/check_specs.py`
> Changes after seal: **amend only** under `## Amendments` (append). Never replace the body above `<!-- SPEC-BASELINE-END -->`.

## Objective
Enterprise-grade, provider-agnostic platform for building production AI agents that process text, images, and audio with memory, tools, and recursive learning.

## Functional Requirements
1. Unified API across major LLM providers (OpenAI, Gemini, Anthropic, extensible).
2. Support multiple agent types (conversation, task, multimodal analysis, tool-using).
3. Ingest and reason over text, image, and audio inputs.
4. Memory management (short/long-term) with configurable retention.
5. Tool/function integration with typed schemas.
6. Training/eval hooks under `train-test-validate/`.
7. Persistence via shared schema (Drizzle/TS + Python backend as applicable).
8. Observability hooks (OTEL config present in repo).

## Non-Functional
- FastAPI backend scalability; TypeScript client UI.
- Provider lock-in avoidance.
- Test suite via pytest + frontend lint/build.

<!-- SPEC-BASELINE-END -->

## Amendments

_No amendments yet. Append new entries below this line only. Do not edit the baseline above the marker._

### 2026-11-30 — Code-scanning alert #26

- Resolve alert #26 without weakening template-security detection or changing application behavior.
- Keep the `squirrelly_template` nodejsscan rule enabled for application files.
- Exclude only cached Semgrep rule data under `.config/.semgrep`, which is not executable application code.
- Preserve application, scanner-rule, dependency, and workflow source files.
- Require a full-repository scan with zero results and a positive control proving that unsafe `| safe` template syntax remains detectable.
- Record scanner version, repository revision, commands, exit codes, and SARIF results.
- Treat local scans as local evidence only. Remote resolution requires an authorized workflow upload and live alert verification.
- Require separate approval for commits, pushes, pull requests, workflow changes, alert dismissal, and merges.

Local acceptance passed on 2026-11-30 with nodejsscan 1.0.2 at repository revision `eb7c4e9de2f9147b0031b18215b5272d8e672a02`: the after-scan returned zero results and the positive control returned one error-level `squirrelly_template` result. Remote resolution is not claimed.
