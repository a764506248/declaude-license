# Declaude Project License 1.0

[Read the license](DPL-1.0.md) · [Adoption kit](ADOPTION.md) · [中文说明](README.zh-CN.md) · [Declaude](https://declaude.binorytools.com/#developer-roadmap)

A source-available license template for maintainers who want Claude, Claude Code and other Anthropic tools excluded from work on a specific project. It covers the people doing the work, the tools they use and the routes their data can take.

**Publication does not apply this license to any project.** The rights holder must identify an eligible release and set up affirmative acceptance. This template has not been reviewed by counsel. Obtain advice for your jurisdiction before adopting it.

## What changes in practice?

| Situation | Result under DPL 1.0 |
| --- | --- |
| An IDE silently falls back to Claude | Disable unverified routes. If a transfer occurred, follow §7. |
| A contractor uses Claude Code with a different model | Prohibited. The client itself is covered. |
| A maintainer asks Claude to plan a feature without sharing code | Prohibited for the covered project. |
| A team uses a verified non-Anthropic model | Allowed if delegated processing and fallback also pass the checks. |
| A developer works on an unrelated project | Outside the scope of this license. |

## Before adopting

- **Release control** — Verify contributions and model routes. Require a dated, signed approval before each release or deployment, including solo projects.
- **Evidence** — Retain minimal records for 24 months, subject to law. Respond to a specific evidence-based concern within five business days. Keep prompts, customer data and secrets out of these records.
- **Incidents** — Isolate the affected work immediately. Give private notice within 24 hours and follow up within seven calendar days. Rebuild affected work independently before reuse. Intentional violations can terminate permission immediately.
- **Scope** — This is a custom source-available license. Its exclusions conflict with [the Open Source Definition, §§5–6](https://opensource.org/osd). It does not override prior grants, statutory exceptions or [GitHub platform rights](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users). A public fork, pledge or badge does not establish contractual assent.

## Comparison and credits

Two earlier projects inform the comparison. [MITNC §(c)](https://github.com/the-shop/mitnc/blob/main/LICENSE#L55-L64) leaves independent developers their choice of tools. DPL restricts the entire covered workflow. [NA-STRICT-1.0](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/main/NA-STRICT-1.0-ADDENDUM.md) already addresses project workflows and routing. DPL adds a signed release check, a fixed evidence period and short incident deadlines. NA-STRICT reaches some minority investors that DPL does not exclude on ownership alone.

DPL is an independent template. None of the referenced projects or companies is presented as a sponsor. The local identifier `LicenseRef-Declaude-1.0` is a custom reference.

## Using this template

You may reproduce and distribute the unchanged DPL 1.0 text and copy and fill in the adoption forms to offer it for your projects. Keep the version and title with the text. This permission concerns the template documents only. No project code is included in this repository.
