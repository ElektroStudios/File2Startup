# File2Startup

## Mandatory project skill

Use `file2startup` for implementation, debugging, code review, refactoring, tests, documentation, build and release preparation in this repository. Select exactly one local copy, using the native skill mechanism when available:

- OpenAI Codex and compatible agents: `.agents/skills/file2startup/SKILL.md`.
- Claude Code: `.claude/skills/file2startup/SKILL.md`.
- Other agents: use their supported discovery mechanism or the `.agents/skills/` copy.

If the preferred copy is unavailable, use its identical alternative. Never combine both copies. Resolve references relative to the selected skill directory. If no copy is accessible, report that limitation instead of inventing its instructions.

## Non-negotiable requirements

- Read the skill and its mandatory coding standards before editing; consult the applicable references and Definition of Done. Explicit user constraints and real project-specific requirements take precedence over general defaults.
- Preserve user-controlled, transparent startup-entry management. Never make unauthorized changes to real startup entries, execute their contents, introduce hidden persistence or bypass security/authorization boundaries. Tests use synthetic data and isolated temporary HKCU keys, never production Run keys.
- Preserve the startup command model, existing localization (en/es/pt), theme preference, native control behavior and the 110% text-scale regression fix. Do not recover obsolete package or UI implementations from historical transcripts.
- Preserve local changes, use the actual supplied source, and do not commit, push, publish or release without explicit authorization. Respect static-only requests. Distinguish static checks, compilation, actual tests and visual verification.
- Keep both technical skill copies byte-identical whenever either changes. Private `NOTES.md`, if present, is not technical guidance; never copy it to the other skill, stage it or include it in public delivery. Do not change `.gitignore` for it.
