# Security scanner findings reviewed as false positives

SkillSpector 2.14.0 (static mode, `--no-llm`) was run on 2026-12-23 against the 15 skills of v0.1.0. It rated ten of them MEDIUM or higher. The flagged lines were read by hand: none of them is malicious behavior. The scores come from the words of the generated command catalogs, not from what the skills do.

| Skill | Score | Rules |
|---|---|---|
| effectcraft | 87 CRITICAL | AE1, RA1, P6, EA2 |
| vectorcraft | 78 HIGH | AE1, MP3, P6 |
| photocraft | 67 HIGH | AE1, MP3 |
| cadcraft | 45 MEDIUM | AE1, EA2 |
| wordcraft | 45 MEDIUM | AE1, EA2 |
| lightcraft | 40 MEDIUM | MP3, AR2 |
| figcraft | 37 MEDIUM | AE1 |
| soundcraft | 36 MEDIUM | MP3, MP2, EA2 |
| artcraft | 35 MEDIUM | RA1, EA2, E1 |
| designcraft | 27 MEDIUM | MP3, EA2 |

## Why each rule fires

- **P6, system prompt leakage:** matches the menu command "Show Rulers" (`view.rulers`, `perspective.grid.rulers`).
- **MP3, memory manipulation:** matches editor commands: "Redefine Character Style", "Delete State" and "Clear History" (undo history), and "Delete Memory Location" (an audio marker).
- **MP2, context stuffing:** matches "Fill Window With Session", a zoom command.
- **RA1, self-modification:** matches the warnings that output files are overwritten.
- **AR2, anti-refusal:** matches "clamped to 5, no warning" in a recipe table.
- **EA2, autonomous decisions:** matches the warnings that a CLI overwrites files without asking, and the After Effects command name `project.deleteWithoutConfirmation`.
- **E1, external transmission:** `craft-clis.ps1` asks the GitHub API for the latest release.
- **AE1, incomplete analysis:** the scanner stopped at its own parse limit, mostly in `references/commands.md`. It is a coverage gap, not a finding about the content.

## What is real

- The CLIs do overwrite existing output files without asking. The skills say so and tell the agent to save under a new name.
- `craft-clis.sh` downloads binaries from GitHub releases. It checks each one against `SHA256SUMS.txt` and, on macOS, requires a notarized Developer ID signature. The checksum file comes from the same release, so it protects against a corrupted download, not against a compromised release.

Review new findings after each catalog update instead of assuming that they belong to this list.
