# Design

## Root cause

Alert #26 comes from nodejsscan's `squirrelly_template` regular expression matching across unrelated definitions inside `.config/.semgrep/semgrep_rules.json`. That file is cached scanner-rule data, not a Squirrelly template or executable application source.

## Selected control

The root `.njsscan` file defines one `ignore-paths` entry for `.config/.semgrep`. This removes scanner artifacts from nodejsscan's input while preserving the rule itself and all application-file coverage.

## Rejected alternatives

- **Disable `squirrelly_template`:** rejected because it would hide real unsafe template findings.
- **Edit cached Semgrep rules:** rejected because generated scanner data is not the source of application risk and may be regenerated.
- **Dismiss the alert without a remediated scan:** rejected because local reasoning alone does not establish remote resolution.
- **Broaden exclusions to HTML, JSON, JavaScript, or template files:** rejected because those formats can contain executable or security-relevant application content.

## Residual risk

Executable templates added beneath `.config/.semgrep` in the future would be excluded from nodejsscan. Keep that directory limited to scanner artifacts and retain other scanning layers for defense in depth.
