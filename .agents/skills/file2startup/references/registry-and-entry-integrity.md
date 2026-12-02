# Registry and entry integrity

File2Startup is a user-facing, consent-driven manager. Preserve the existing legitimate workflow without expanding it into concealed or automatic persistence. Never create actual startup entries during development, testing or inspection; never execute the contents of a registry value. Do not bypass elevation, OS security checks or user confirmations. Avoid using real registry contents as fixtures or logging user-specific paths, tokens and command arguments.

## Scope and identity

- `StartupRegistryKeys` is the authoritative scope mapping. Stable IDs are `CurrentUserKey` and `AllUsersKey`; translated labels are display text only. Main uses `RegistryView.Default` consistently; on a 64-bit OS the effective view depends on process architecture. The app does not enumerate every registry view, startup folder, task or service. Keep scope explicit; do not silently broaden the supported registry surface or add background behavior.
- Current All Users UI and list access are gated by `Main.IsProcessElevated`. Keep the disabled-state tooltip and status notice. Do not confuse the current application's UI policy with the OS access-control policy. Never elevate or weaken ACLs just to pass tests.
- Listing opens the key read-only and uses `RegistryValueOptions.DoNotExpandEnvironmentNames`. Raw non-string values are projected for display (String() joined, others converted invariantly). That projection is not a lossless editable registry value. Preserve kind and raw identity in future edits if needed; prevent accidental conversion/destructive round trips of unsupported kinds.
- A selected row is identified by its scope tag and value name, not row index or localized text alone. Preserve selection when refreshing and sorting. A missing/stale row is a normal UI boundary state; disable actions without selection. Do not mutate entries based solely on a stale display snapshot.

## User actions and errors

- Add/overwrite and delete operations require explicit user intent. Overwrite/delete prompts default to No. Cancel leaves the underlying entries untouched. Confirm correct scope, name and current data before destructive operations. Report access-denied, missing keys, concurrent change and partial failures clearly, with no silent fallback to another key or scope.
- Send to Item Builder fills fields; it separately asks whether to delete the original. This is not an atomic move/replace operation. Warn clearly on parsing failure and keep original data recoverable; never delete or replace unsupported entries without the user's informed decision. Do not launch the command to test parsing.
- Open in Regedit is a user-triggered navigation action. Keep it separate from automated tests; do not set a real Regedit LastKey or launch Regedit in test runs.
- Keep registry helpers scoped to explicit caller-supplied paths and RegistryView. Use deterministic disposal for every owned RegistryKey including child keys; check missing-key races and preserve the original error. Keep root-only path parsing and canonical aliases covered. If reviewing recursive CollectSubKeys, use an iterative, bounded traversal with proper handle ownership; do not expand enumeration scope beyond caller request.
- Validate input and dependent settings serialization before mutations where feasible; verify actual operation results and distinguish successful registry write from failed MRU/settings save. Do not assert success solely because a named value exists after writing. Preserve existing value kinds on edits where supported, and treat unsupported types as read-only until a safe explicit contract is implemented.

## Test isolation

Use the existing RegistryUtilIntegrationTests pattern under a unique temporary HKCU test subkey (`Software\File2Startup.Tests\{guid}`), never actual startup keys, HKLM, or Regedit settings. Clean only the exact test-owned subtree; parent cleanup must not remove other test/user data. Test root/path/scope resolution as pure strings and UI decisions using fakes. No production registry writes or auto-launch testing on a user's machine.
