# Methodology

How findings in this repository were produced: a human-directed, agent-executed vulnerability research workflow using a general-purpose AI assistant. I do security research on the side as a hobby / for fun / learning experience, and I use AI to assist me. This page documents who does what.

## Principles

- Lab only: all testing in local Docker labs on my own systems, localhost only.
- Private disclosure first: findings are reported privately to the vendor, one vulnerability per report, and published here only after a fix/advisory.
- Manual reproduction gates filing: nothing is filed under my name unless I reproduce it myself in my own lab.
- Severity is bounded by what was actually proven, not what a pattern suggests.

## Stage boundaries

1. **Objective and target (human).** I choose the product, pin the version, and set the goal.
2. **Static triage (agent).** Cross-file tracing: entry point → guard/validation → sink. Candidates are ranked; likely-safe paths are closed with reasons.
3. **Stage transition (human).** I decide whether to proceed to dynamic testing, rescan for variants, or stop.
4. **Dynamic testing (agent lab).** Candidates are tested in a separate localhost lab, controls first, with teardown verified. A static candidate is not a finding until it reproduces live.
5. **Variant analysis (agent).** After a confirmed finding, the pattern (e.g., missing owner check, unauthenticated file read, SSRF fetch) is generalized and sibling endpoints/components are checked for the same shape.
6. **Manual validation (human lab).** I reproduce each finding myself with identity checks, control legs, and separate markers per leg. If I can't recreate it, I don't file it.
7. **Disclosure (human).** Reports are genericized (roles/placeholders, not lab usernames or object IDs), written in advisory format with CVSS and CWE, AI assistance disclosed, and submitted privately.
8. **Patch verification (agent).** Fixed versions are diffed against the vulnerable pin: is the guard at the right layer, are there alternate routes around it, did anything regress? Published advisory ≠ fix shipped in that version — verify by diff.
9. **Publication (human).** Public writeups only after vendor fix/advisory, with fix status stated exactly.

## Human vs. agent

| Human researcher | AI agent |
|---|---|
| Target and objective | File/component selection within a stage |
| Stage transitions | Repository slicing and candidate ranking |
| Manual reproduction (filing gate) | Cross-file data-flow tracing |
| Severity bounding | Variant/bypass pattern search |
| Disclosure and maintainer communication | Lab test and control design |
| Public claims | Patch diffing and regression notes |

Characterization: AI-assisted security research with bounded autonomy — autonomous execution inside human-directed stages, not autonomous discovery end to end.

## Validation requirements

- Controls first, unless the control itself consumes the test object (e.g., opening a notification deletes it) — then candidate legs run first and the owner check goes last.
- Identity check before candidate legs; mixed-auth requests invalidate proof.
- Separate markers per leg so legs don't interfere; a discriminating marker when status codes alone don't distinguish success.
- Environment is stated for every result: whose lab, which version, how it runs. Agent-lab confirmation and human-lab reproduction are never blurred.

## Results tracking

Metrics I track: validated finding rate, unique vs. duplicate rate, variant discovery rate, patch verification accuracy, bypass discovery rate, human intervention rate, and time per validated finding — distinguishing previously known, independently rediscovered, and novel findings where that can be established.
