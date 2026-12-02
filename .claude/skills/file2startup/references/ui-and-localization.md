# UI and localization

## Layout and behavior

- Keep two panel-based pages, Item Builder and Startup List, selected by tab-like ToolStrip buttons. Do not restore the hidden TabControl design. Keep captions above inputs, compact auto-sizing, and status bar for elevation and entry count rather than replacing the title.
- **Recent Files stays at the top of Item Builder**, in its integrated drop-down ToolStrip, with the original clock/list `recent_files.png` icon. The user expressly rejected a large bottom button without icon. Keep startup type radio options vertical, Add button beside them aligned at the bottom, and no large empty filler space below either page. Fit initial client height to builder content, then respect minimum size and user resizing. Avoid forced fixed sizes that clip es/pt labels.
- Keep file picker and supported file drop behavior, including returning to Item Builder when a file is dropped from Startup List. Distinguish a hint from a real value; remove hints before replacing inputs or applying colors, restore afterwards. Preserve localized missing/invalid input and registry error messages. Do not confuse empty fields with their displayed hint strings.
- Startup List: default Name ascending, identity-based selection recovery, full value tooltips, no red missing-image glyph for missing icons. Action buttons depend on SelectedRows.Count, not whether the collection exists. Recompute entry count and buttons even when load fails; preserve truthful error state rather than treating partial data as a complete refresh.
- `ControlHintManager` has static shared state and event handlers; preserve null-container/active-control fixes and remove subscriptions for disposed controls. `CenteredMessageBox` and `WindowMagnetizer` remain distinct helpers, not replacements for native keyboard/focus behavior.

## Localization

- `UIStrings` contains all active en/es/pt Main strings; `Culture` setting defaults to `en`, neutral language resolver falls back to English. Preserve supported language table completeness, correct placeholder arity and localized count pluralization. Never use translated scope names as stable identities. Update all translations when adding or changing a visible string. This is a deliberate exception to English-only UI defaults.
- Keep Main layout adaptive and shared across languages. About follows selected language/theme; retain its actual designer resources. Preserve selected-language check state and persistent Culture setting. Tests should use CultureScope or explicit restoration where relevant; do not save personal settings to the real user profile.

## Resources

- `My Project/Resources.resx`, generated `Resources.Designer.vb` and project item registration must agree, using normal Visual Studio resource generation. `plus`, `delete`, `pencil`, `registry`, `refresh` correspond to the five IconButtons; `recent_files` remains the top drop-down icon. Maintain relative file references; no hardcoded base64 external icons or arbitrary replacement of the user's assets. If resource editor is broken, compare generated output/Run Custom Tool and actual project includes before replacing files. Never apply text encoding normalization to PNG/ICO/archives.
