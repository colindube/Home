# AGENTS.md

## Cursor Cloud specific instructions

This repo is the legacy `aspnet/Home` project: the **DNVM** (.NET Version Manager) shell/PowerShell scripts (`dnvm.sh`, `dnvm.ps1`, `dnvminstall.*`) plus **ASP.NET 5 / DNX** sample apps under `samples/`. It targets the pre-.NET-Core DNX toolchain (`dnx`, `dnu`, `dnvm`). There is **no lint or automated test tooling** in this repo, and there are no build scripts, package manifests, or CI workflows.

### Toolchain (non-obvious)

- **Mono is a required system dependency** to execute the `dnx-mono` runtime. It is installed via apt (`mono-complete`) and captured in the VM snapshot; it is intentionally NOT in the update script (system deps don't belong there). If `mono --version` fails, reinstall with `sudo apt-get install -y mono-complete`.
- The **DNVM tool** is installed to `~/.dnx/dnvm/dnvm.sh` by the update script (copied from the repo's own `dnvm.sh`). Load it into a shell with `source ~/.dnx/dnvm/dnvm.sh` (or source the repo copy directly: `source ./dnvm.sh`).

### Installing a DNX runtime (important gotcha)

- `dnvm upgrade`, `dnvm install latest`, and the unstable `-u` feed **do not work anymore**: the old MyGet `aspnetvnext` feed now HTTP 302-redirects and DNVM's internal `curl` does not follow redirects, so "find latest" fails.
- Instead install a **specific version from the stable nuget.org feed**, which still serves the `dnx-mono` package:
  ```bash
  source ~/.dnx/dnvm/dnvm.sh
  dnvm install 1.0.0-rc1-update2 -r mono -y      # downloads + unpacks the runtime from nuget.org
  dnvm use 1.0.0-rc1-update2 -r mono             # activate it on PATH for this shell
  ```
  `dnvm list` / `dnvm alias` then show/manage installed runtimes. Installed runtimes live under `~/.dnx/runtimes/` (captured in the snapshot).

### Running the samples

- **ConsoleApp works end to end** (its dependencies resolve from nuget.org v3):
  ```bash
  cd samples/1.0.0-rc1-final/ConsoleApp
  dnu restore
  dnx run        # prints: Hello World
  ```
- **HelloWeb / HelloMvc (Kestrel, port 5004) cannot be restored today.** Their `Microsoft.AspNet.*` `rc1-final` packages lived on the now-defunct `aspnetrc1` MyGet feed, and nuget.org's v2 endpoint no longer returns valid responses for some transitive packages, so `dnu restore` fails for the web samples. Treat the web/MVC samples as non-runnable historical artifacts.
