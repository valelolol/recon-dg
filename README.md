# RECON-DG — Dependency Risk Mapper

RECON-DG takes a Python project and answers one question: **do its dependencies
combine into a real security threat?** It inventories the dependency graph,
checks every package against known vulnerability data (OSV-Scanner, NVD),
scores *systemic* risk — whether individually low-severity flaws chain along
critical dependency paths into a genuine exposure (PHEI path-max scoring) —
and explains each finding in plain language. It never fabricates dependency
edges or vulnerability data: everything shown comes from a real scanner run,
and when the data is insufficient the app says so instead of inventing a score.

The pipeline in one pass:

1. **Inventory** — parse the manifest (`pyproject.toml`) and lockfile
   (`uv.lock` / `requirements.txt`) into a dependency inventory.
2. **Scan** — run the pinned OSV-Scanner (2.6.0) against the lockfile and
   collect real, evidence-backed CVE / PYSEC / GHSA findings.
3. **Graph & risk** — derive the dependency graph from the lockfile
   (topology marked *known* — no invented edges) and score systemic risk with
   PHEI path-max scoring.
4. **Explain** — every finding gets a plain-language explanation: grounded and
   deterministic by default, optionally enriched by an AI model you configure.
5. **Remediate safely** — propose a bounded version bump (only a version the
   scanner itself marks as fixed), require an explicit human approval naming
   the exact package and version, apply it with a backup, rescan, and report
   what is resolved, unchanged, or regressed.

> **Status:** v0.2 is an interim demo release of a student research prototype,
> not a finished production application.

## ⬇️ Download the Windows demo

**[Download RECON-DG v0.2 for Windows](https://github.com/valelolol/recon-dg/releases/tag/v0.2)**

The release contains three assets:

| Asset | What it is |
|---|---|
| `recon-dg-windows-v0.2.zip` | The tested Windows executable — extract to get `RECON-DG.exe` |
| `recon-dg-example-project.zip` | A small example project with known CVEs (PyYAML 5.1, requests 2.28.0, urllib3 1.21.1) — upload this to try the full flow |
| `SHA256SUMS.txt` | SHA-256 checksums for both ZIPs |

The executable was built by GitHub Actions from the verified source revision
(`df5349b`, Windows CI run 47868649296) and passes an automated self-test that
runs a real scan against both the source tree and the frozen executable.

## Try it in five minutes (Windows)

1. **Download** both ZIP assets from the v0.2 release.
2. **Extract** `recon-dg-windows-v0.2.zip` — you get `RECON-DG.exe`.
   (Optional: verify it first with
   `Get-FileHash .\RECON-DG.exe -Algorithm SHA256` against `SHA256SUMS.txt`.)
3. **Launch** `RECON-DG.exe`. A dashboard window opens, bound to `127.0.0.1`
   (local only — nothing is exposed to your network).
   - **First launch needs internet.** The app locates two pinned tools it
     shells out to — OSV-Scanner 2.6.0 and uv 0.12.17 — and, if they are not
     already present, downloads them into
     `%LOCALAPPDATA%\recon-dg\tools`. This happens once.
   - **Scanning needs network access** to the OSV vulnerability API. The app
     checks reachability at startup and tells you if it cannot get there.
4. **Upload the example project** — click **Upload project** and select
   `recon-dg-example-project.zip`.
5. **Scan** — run the scan. The **Risk Report** tab shows the findings grouped
   by severity, the dependency graph (7 nodes derived from the lockfile), and
   the systemic-risk score.
6. **Review a finding** — open any finding to see its advisory IDs, severity,
   and a plain-language explanation of what it means.
7. **Approve an update** — open the **Remediation** tab and review the
   proposed bounded fix (for the example project: PyYAML 5.1 → 5.4, the
   highest version the scanner marks as fixed). Click **Approve and apply** —
   the approval must name the exact package and target version, and no patch
   is ever applied without it. The original files are backed up before any
   change.
8. **Click Verify** — RECON-DG rescans the patched project and reports which
   advisories are **resolved**, **unchanged**, or **regressed**. Only the
   after-scan confirms a fix; nothing is claimed without a real rescan.
9. Optional — **Export updated project** saves the remediated working copy as
   a separate ZIP. Your original upload is never modified.

### Works without an AI model

Everything above runs with **no model and no API keys**: the inventory, scan,
dependency graph, risk scoring, explanations, remediation proposal, approval
gate, and verification are all deterministic and grounded in scanner output.
Deterministic explanations are labeled *"deterministic fallback:"* in the
finding view, so you always know which layer produced the text.

### Optional: connect a model for richer explanations

The **Settings** tab accepts an OpenAI-compatible endpoint for plain-language
explanations:

- **Base URL** — e.g. a local llama.cpp / llama-swap server at
  `http://127.0.0.1:8080/v1`, or any OpenAI-compatible API endpoint.
- **Model name** — the model the endpoint serves.
- **API key** — optional; many local endpoints need none. Keys are sent only
  to the endpoint you configure, are never displayed in the UI, and persist
  across restarts.

With a model active, findings show *AI (local model)* explanations with the
deterministic fallback still available per finding. Without one, the app runs
fully in deterministic mode — no feature is locked behind a model.

## Build from source

Requires **Python 3.11+** and internet access (for dependencies and the
pinned scanner tools).

```bash
git clone https://github.com/valelolol/recon-dg.git
cd recon-dg
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pip install pyinstaller pywebview   # only needed to build the .exe
```

Run the dashboard from source:

```bash
python -m src.desktop            # desktop window (Windows/macOS/Linux)
python -m src.web                # headless dashboard server instead
python -m src.desktop --self-test --require-scan   # automated end-to-end check
```

Build the Windows executable (the exact command codified in
[`.github/workflows/windows-desktop-build.yml`](.github/workflows/windows-desktop-build.yml),
which runs on a Windows runner and self-tests both the source tree and the
frozen executable):

```powershell
pyinstaller --onefile --windowed --name RECON-DG `
  --add-data "src/web/dashboard.html;src/web" `
  --add-data "src/desktop/resources;resources" `
  --add-data "src/web/assets;src/web/assets" `
  --collect-all webview src/desktop/app.py
```

Run the test suite:

```bash
python -m pytest        # 547 passed, 7 skipped on the v0.2 tree
```

Design and contract documents: [`ARCHITECTURE.md`](ARCHITECTURE.md),
[`DECISIONS.md`](DECISIONS.md), [`docs/specs/`](docs/specs/),
[`docs/diagrams/`](docs/diagrams/).

## Credits

Built by the RECON-DG team:

- **Valentin Nevarez** — scanner pipeline, NVD/OSV integration, and the
  systemic-risk engine; project lead.
- **Nicholas Cancino** — dependency manifest and lockfile parsers; project
  documentation and status tracking.
- **Christian Rodriguez** — dashboard rendering validation; test harness and
  examples.
- **Aliyan Javed** — end-to-end demo validation and the demo script.

## License

Released under the MIT License — see [LICENSE](LICENSE).