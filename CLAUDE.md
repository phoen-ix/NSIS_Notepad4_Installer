# NSIS Notepad4 Installer

An NSIS script that builds a Windows installer for the bundled Notepad4 release (Notepad4 +
matepath, English x64), with optional Windows Notepad replacement and an opt-in online fetch of
the latest release. Public; the installer is published on the GitHub releases page. README is the
user and maintainer guide.

## Commands

```
makensis -WX -V2 Notepad4_en_x64.nsi "-XOutFile \"$RUNNER_TEMP/notepad4-install.exe\""   # ci.yml compile
E2E_INSTALL=1 bash scripts/e2e.sh                       # Windows throwaway VM only; elsewhere compiles and stops
DOCS_TOUR_INSTALL=1 bash scripts/docs-screenshots.sh    # Windows throwaway VM only: the screenshot tour
fleet check NSIS_Notepad4_Installer
```

## Layout

- `Notepad4_en_x64.nsi` - the installer; `psexec.nsh` - PowerShell exec macros.
- `Notepad4_en_x64_<version>/` - the bundled Notepad4 release files (six, from upstream's zip).
- `check_update.ps1`, `download_update.ps1` - the online fetch, embedded and run from `$PLUGINSDIR`.
- `e2e/` - PowerShell e2e tests (`COVERAGE.md` maps features to tests); `scripts/` - `e2e.sh`,
  the screenshot tour (`docs-screenshots.sh`, `docs-tour.ps1`).

## Conventions

- Conventional Commits.
- A new Notepad4 release follows README "Updating to a new Notepad4 release" (folder
  renamed, `BUNDLED_VERSION` equal to the GitHub tag, `License.txt` with a UTF-8 BOM).
- `.nsi`, `.nsh` and `.ps1` check out CRLF; the bundled release folder is `-text` (byte for byte).

## Invariants

- No network access unless the online fetch is chosen (`/UPDATE` or the component).
- The online fetch keeps every file in `$PLUGINSDIR`, never `%TEMP%`, and installs a download only
  if its SHA-256 matches the release asset's digest; a missing digest is a rejection.
- `makensis -WX`: a warning is a failure.
- Machine-wide only, no MultiUser (the fleet standard's exception): replacing Notepad needs HKLM Image File
  Execution Options and `Remove-AppxPackage`, which a per-user install cannot do.
- e2e and the screenshot tour really install and replace Windows Notepad: they refuse to run
  without `E2E_INSTALL=1` / `DOCS_TOUR_INSTALL=1`. CI runs e2e on windows-2022 (pre-Windows 11
  branch) and windows-2025 (Windows 11 branch).
