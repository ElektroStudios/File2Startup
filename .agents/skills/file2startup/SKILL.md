---
name: file2startup
description: >-
  Maintain, audit, test and refactor File2Startup, the VB.NET .NET Framework 4.8 Windows startup-entry manager. Covers StartupCommand, RecentFileEntry, RegistryUtil, localized Item Builder and Startup List, WinForms themes, DPI-safe IconButton, registry safety and MSTest. Usar para cambios, revisión, bugs, pruebas, documentación, temas, registro y entregas de File2Startup.
---

# File2Startup engineering protocol

Read [coding standards](references/coding-standards.md) in full before writing code, tests or scripts. Keep the complete general standards, applying desktop and scripting rules only where relevant. Explicit user requests and the concrete project contracts below take precedence. Use English for code, XML docs, tests, commit text and project documentation; communicate results in Spanish unless requested otherwise. Existing Spanish/Portuguese UI translations are required functionality.

## Workflow

1. Inspect the current working tree or supplied archive, solution, project files and relevant tests. Read [repository and standards](references/repository-and-standards.md). Do not replace current files with stale copies or assume the README describes every implementation detail.
2. Read [startup command and recent files](references/startup-command-and-mru.md) for parsing, serialization, identity and round-trip behavior; [registry safety](references/registry-and-entry-integrity.md) for registry access and entry actions. Never execute inspected command lines or modify actual startup entries for tests.
3. For desktop changes read [UI and localization](references/ui-and-localization.md) and [theming and native rendering](references/theming-and-native-rendering.md). Preserve native input and accessibility, layout, icon separation, resource ownership and language coverage.
4. Review [lessons and regressions](references/lessons-and-regressions.md) before changing any affected behavior. Distinguish established contracts from historical proposals, implementation limitations and unverified audit candidates. Do not silently fix unrelated components.
5. Follow [testing and verification](references/testing-and-verification.md) and [delivery and release](references/delivery-and-release.md). Run only authorized, feasible checks; no fake success or destructive integration tests.

## Definition of Done

- Minimal, coherent changes with actual target/package compatibility, complete XML docs and preservation of unaffected behavior. Verify explicit classic-project registration and resource consistency.
- User-authorized entry operations are scoped to the intended identity, with confirmation for overwrite/deletion and truthful outcomes. No live startup changes or execution in tests. No silent loss of arguments, value types or data.
- Regression tests cover the original failure, boundary conditions and observable behavior. Keep the actual MSTest framework; use STA for control/native-window tests. Verify Windows-specific behavior separately from portable tests.
- Preserve layout at 110% text scaling, en/es/pt strings, both themes, and native interaction when relevant. Static review and builds are not evidence of visual correctness.
- Report changed files, limitations, actual build/test counts and pending manual checks. Follow explicit static-only requests. Deliver changed-only ZIP paths when requested; provide English commit title/body for the user to commit.
