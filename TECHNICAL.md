# Technical Notes

## Change surface

- `.njsscan`: YAML configuration with a single path exclusion.
- No application or vendored scanner source is modified.

## Verification

Run from the repository root with nodejsscan 1.0.2:

```bash
njsscan --sarif . -o /tmp/multimodal-after.sarif
```

A clean scan exits `0`, reports `executionSuccessful: true`, and contains zero SARIF results.

Use a separate positive-control HTML file containing:

```html
<div>{{ userInput | safe }}</div>
```

Scanning that file must exit `1` and produce exactly one error-level `squirrelly_template` result. This proves that the narrow path exclusion did not disable the rule.

## Current evidence

Independent verification on 2026-11-30 used repository HEAD `eb7c4e9de2f9147b0031b18215b5272d8e672a02`. Both after-scan and positive-control assertions passed. `git diff --check` passed and the only initial repository change was the untracked `.njsscan` configuration; project records were then added to satisfy repository documentation requirements.

The immutable requirements baseline was restored verbatim and changed only by an appended amendment. The checker referenced by that document, `Structure/spec-immutability/scripts/check_specs.py`, is absent at this revision; a repository-wide filename search found no `check_specs.py`, so checker success is not claimed.

## Remote boundary

No remote alert, workflow, branch, commit, pull request, or repository setting has been changed. A fresh authorized GitHub code-scanning upload and alert query are required before closure.
