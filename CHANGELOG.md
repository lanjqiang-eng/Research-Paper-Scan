# Changelog

## v0.2.0
- Rename Research Radar to Research Paper Scan (`research-paper-scan`).
- Assign display numbers after final topic/priority sorting; use one list for MD, HTML and CSV; preserve stable paper IDs.
- Separate audit into Markdown, HTML and JSON; body links to audit only.
- Concise incremental output, with optional inclusive upper run bound; `stats` reports last_run_id.
- Align initial search, same-topic update and cumulative export instructions.
- Add numbering, audit isolation, linked-version and replay regression checks. No schema migration needed.
- Full API coverage and platform installation remain unverified in the current environment.
