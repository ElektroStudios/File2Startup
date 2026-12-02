# Testing and verification

## Existing suite

`Source/File2Startup.Tests` is SDK-style MSTest 4.5.2, net48, AnyCPU, Prefer32Bit false, assembly DoNotParallelize. Keep MSTest, existing public APIs and test categories. Existing source includes ordinary TestMethod and STATestMethod cases; count data rows by actual runner, not source method count. Use real assembly references rather than inventing alternative app builds. The tests have public helper access; do not invent InternalsVisibleTo if not required by the actual source.

- Core: StartupCommandTests, RecentFileEntryTests, RecentFileListTests, StartupRegistryKeysTests, ThemePreferenceTests.
- Tools: RegistryUtilPathTests, RegistryUtilIntegrationTests, FileSystemUtilTests, ImageUtilTests, UtilReflectionTests, ControlHintManagerTests, CenteredMessageBoxTests, WindowMagnetizerTests.
- Interop: NativeRectangleTests, Win32DefinitionsTests (pointer sizes and SDK layout).
- UserInterface: MainTests (shared IsProcessElevated only), ThemeManagerTests, ThemePaletteTests, ThemedToolStripRendererTests, IconButtonTests, ToggleSwitchTests, UIStringsTests, WindowThemeUtilTests. MainTests intentionally avoids constructing Main because it reads and saves settings. Preserve this guard unless dependencies are isolated. ThemePreference's integration test may read the Windows theme setting; do not change it.

## Coverage and isolation

- Tests use deterministic injected existence checks, inert synthetic command text, temporary directories and test-owned HKCU keys. Never open production startup keys for test data, create real Run entries, execute startup commands, launch Regedit, elevate privileges, or persist real My.Settings. Restore thread cultures and all modified static state; dispose temporary GDI objects and STA forms. Keep desktop tests serialized, with bounded waits. Do not use blanket catch/skip to hide a failure.
- For registry behavior, validate exact type, raw data, identity and failure outcome in isolated fixtures; test missing-key races and settings failure via seams rather than real system state. For UI, test selected-row states, layout stability, both theme modes, all languages, hint recovery, 110% text scale and font/DPI separately. Pixel tests must cover actual icon/text separation and complete descenders in both flat and standard styles; avoid hardcoded screen colors that depend on the machine.
- Preserve historical regressions in test assertions; if a behavior change is authorized, update expectations with a documented reason. Do not weaken assertions to hide failing native tests. Mono/net8 auxiliary runs only verify their tested subset, never actual net48 Win32 behavior. The historical conversation reported 118 then 168 portable cases, 295 Mono passes with 19 platform failures, and 52 UI passes under Mono after IconButton fixes. These are historical claims, not a current run.

## Build and test on Windows

Use Visual Studio MSBuild with .NET Framework 4.8 targeting pack and an SDK/test host compatible with the project's packages. Locate actual tools (PATH or vswhere); report unavailable tools. Use repository root, not guessed path. Current Sonar workflow uses nuget restore and MSBuild Release with GenerateResourceUsePreserializedResources=false. AppVeyor uses Visual Studio 2026 image, nuget restore, MSBuild Release and unfiltered dotnet test on the solution. Do not claim UI/Integration are excluded by CI. Do not clear global caches or install dependencies without authorization. If explicitly static-only, skip all commands that restore/build/test. Example Windows PowerShell, from repo root, after checking tools:

```powershell
$solution = Join-Path (Get-Location) 'Source\File2Startup.sln'
$testProject = Join-Path (Get-Location) 'Source\File2Startup.Tests\File2Startup.Tests.vbproj'
& nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& msbuild $solution /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('File2Startup-tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $testProject -c Release --no-build --no-restore --logger 'trx;LogFileName=results.trx' --results-directory $results
$testExitCode = $LASTEXITCODE
$trxPath = Join-Path $results 'results.trx'
if (-not (Test-Path -LiteralPath $trxPath -PathType Leaf)) { throw 'Missing test results.' }
[xml]$trx = Get-Content -LiteralPath $trxPath -Raw
$c = $trx.TestRun.ResultSummary.Counters
if ($null -eq $c) { throw 'Missing test counters.' }
$c | Format-List *
if ($testExitCode -ne 0 -or [int]$c.total -le 0 -or [int]$c.executed -ne [int]$c.total -or [int]$c.passed -ne [int]$c.total) { throw 'Test run did not fully pass; inspect TRX.' }
```

Only run the full suite in a suitable isolated Windows session after inspecting its side effects; use `--filter 'TestCategory!=UI&TestCategory!=Integration'` for a deliberately restricted subset, noting that untagged tests can still require Windows (e.g. MainTests). Do not label filtered tests portable without auditing them. Capture actual exits and TRX counters, skipped/inconclusive/aborted and failed cases; zero discovered tests is not success. Do not reuse stale outputs with --no-build. This example is not an executed verification.

## Manual verification (Windows)

Both themes, all three languages, actual 110% text scale plus DPI changes, repeated layout and resize; original top Recent Files menu/icon, vertical startup type controls and compact layout; five icon buttons with full descenders, native focus and keyboard; dark title bar/scrollbars after theme toggles and handle recreation; selection/no-selection and benign error handling with isolated substitutes; docking at edges across monitors, settings in disposable profile only. Report which checks were performed. Build and static inspection cannot certify visual behavior.
