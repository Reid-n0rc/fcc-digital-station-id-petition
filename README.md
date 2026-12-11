# FCC Digital Station Identification Petition (47 C.F.R. § 97.119)

> **⚠️ Not legal advice.** This repository contains AI-assisted research and draft FCC
> filings. Nothing here should be filed with the FCC, relied upon, or treated as correct
> until reviewed by a licensed attorney qualified in FCC/communications law.

Draft Petition for Rulemaking (47 C.F.R. § 1.401) and alternative Request for Declaratory
Ruling (47 C.F.R. § 1.2) seeking to modernize 47 C.F.R. § 97.119 across amateur digital
voice and data modes—aligning § 97.119(b)(3) with published digital codes under
§ 97.309(a)(4) and accommodating brief (<100 ms) machine-to-machine control, registration,
affiliation, and link-establishment bursts (such as amateur trunked radio systems,
conventional repeater wake-up/polling, HF ALE/ARQ link handshakes, and digital roaming
registrations).

## Repository Contents

- [`AGENTS.md`](./AGENTS.md) — persona, research standards, redmark-for-review workflow, and filing specifics
- [`RESEARCH.md`](./RESEARCH.md) — ECFS research workflow using `Reid-n0rc/fcc-ecfs-mcp`
- [`FORMATTING.md`](./FORMATTING.md) — 47 C.F.R. § 1.49 formatting and citation rules
- [`CLAUDE.md`](./CLAUDE.md) — loads `AGENTS.md` automatically
- [`.mcp.json`](./.mcp.json) — local `fcc-ecfs-mcp` configuration
- [`.github/workflows/`](./.github/workflows/) — automated `build-pdf.yml` and GitHub Pages `pages.yml`
- [`sources/`](./sources/) — primary-source FCC orders and technical standards

## Status (Work-in-Progress Checkpoint)

**Saved before session restart:**

1. **Completed:**
   - Created and renamed public GitHub repository [`Reid-n0rc/fcc-digital-station-id-petition`](https://github.com/Reid-n0rc/fcc-digital-station-id-petition).
   - Initialized repo with kit files (`AGENTS.md`, `CLAUDE.md`, `FORMATTING.md`, `RESEARCH.md`, `LICENSE`, `.gitignore`, `.mcp.json`) and GitHub Actions workflows (`build-pdf.yml`, `pages.yml`).
   - Queried ECFS via `fcc-ecfs-mcp` (found `RM-11826` / Dukish `id=1020726398395` & `DA-19-1054` `id=1021265366970`; `RM-11831` / Kolarik `id=100918881206`; `RM-11347` / Zook `id=5513677869`; `INBOX-1.401` UtahDRN `id=107153032718309`; `RM-11699` `id=6017448744`).
   - Downloaded primary FCC order PDFs into `sources/`: `DA-07-3069`, `DA-09-2564`, `DA-10-879`, `DA-12-795`, `DA-19-1054`, and `FCC-23-93`.
2. **Next Steps on Resume:**
   - Read and verify the downloaded PDFs in `sources/`, plus fetch/verify `RM-11831` (Kolarik), `RM-11347` (Zook), `INBOX-1.401` UtahDRN (`107153032718309`), current eCFR text, and ETSI/TIA/NXDN/M17/FreeDV/ALE specs; populate `sources/README.md`.
   - Draft `STRATEGIC_ANALYSIS.md` and `PETITION.md` (with § 97.119 redlines, broad multi-mode digital-code & control-burst scope, and repeater coordination / LBT explanation).
   - Adapt `build_pdf.py` (WeasyPrint 70.0) and `build_html.py` from `fcc-special-event-call-sign-petition`, verify § 1.49 layout/links/numbering, push to `main`, and verify GitHub Pages deployment.
