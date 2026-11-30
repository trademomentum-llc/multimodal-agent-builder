# Changelog

## 2026-11-30

### Security

- Added a narrow nodejsscan exclusion for cached `.config/.semgrep` scanner rules to address false-positive alert #26 without disabling `squirrelly_template` detection.
- Independently verified a zero-result full-repository after-scan and a one-result unsafe-template positive control with nodejsscan 1.0.2.
- Left remote alert #26 open pending an authorized remediated scan upload and live alert verification.

### Documentation

- Appended an amendment to the existing immutable requirements document and added design, technical, and change records for the scoped code-scanning remediation.
