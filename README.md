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

- [`PETITION.md`](./PETITION.md) — single source of truth for the draft Petition for Rulemaking and alternative Request for Declaratory Ruling
- [`Petition_for_Rulemaking.pdf`](./Petition_for_Rulemaking.pdf) — generated 47 C.F.R. § 1.49-compliant filing PDF (built via `python3 build_pdf.py`)
- [`STRATEGIC_ANALYSIS.md`](./STRATEGIC_ANALYSIS.md) — legal and technical strategy memorandum, precedent matrix, and risk analysis
- [`build_pdf.py`](./build_pdf.py) — WeasyPrint 70.0 PDF builder with page-bottom footnotes, landscape table support, and live TOC page numbers
- [`build_html.py`](./build_html.py) — GitHub Pages HTML builder outputting `site/index.html`
- [`AGENTS.md`](./AGENTS.md) — persona, research standards, redmark-for-review workflow, and filing specifics
- [`RESEARCH.md`](./RESEARCH.md) — ECFS research workflow using `Reid-n0rc/fcc-ecfs-mcp`
- [`FORMATTING.md`](./FORMATTING.md) — 47 C.F.R. § 1.49 formatting and citation rules
- [`CLAUDE.md`](./CLAUDE.md) — loads `AGENTS.md` automatically
- [`.mcp.json`](./.mcp.json) — local `fcc-ecfs-mcp` configuration
- [`.github/workflows/`](./.github/workflows/) — automated `build-pdf.yml` and GitHub Pages `pages.yml`
- [`sources/`](./sources/) — primary-source FCC orders, ECFS filings, and technical standards, indexed in [`sources/README.md`](./sources/README.md)

## Status

1. **Completed:**
   - Verified current Title 47 eCFR rule text (`up_to_date_as_of: 2026-12-09`) for 47 C.F.R. §§ 1.2, 1.49, 1.401, 1.405, 1.407, 97.1, 97.3, 97.101, 97.113, 97.119, 97.205, 97.215, 97.305, 97.307, and 97.309.
   - Retrieved and verified primary FCC orders, ECFS filings, ETSI DMR specifications (`TS 102 361-1`, `-2`, `-4`), and WSJT-X FT4/FT8 protocol documentation in [`sources/`](./sources/), indexed in [`sources/README.md`](./sources/README.md).
   - Drafted [`STRATEGIC_ANALYSIS.md`](./STRATEGIC_ANALYSIS.md) and [`PETITION.md`](./PETITION.md) with proposed redlined text for 47 C.F.R. § 97.119(a), (b)(3), and (h).
   - Adapted [`build_pdf.py`](./build_pdf.py) and [`build_html.py`](./build_html.py) and verified `Petition_for_Rulemaking.pdf` against 47 C.F.R. § 1.49 dimensions, ≥12-pt font size, clickable footnotes/URIs, live TOC slugs, and sequential paragraph/footnote numbering.
2. **Remaining Pre-Filing Verification (for Petitioner Review):**
   - Fill in `[Date to be added prior to filing]` in [`PETITION.md`](./PETITION.md) (signature block and verification) on the filing date.
   - Re-run ECFS searches for `RM-11831`, `WT Docket No. 16-239`, `GN Docket No. 25-133`, and `INBOX-1.401` immediately prior to filing to confirm no intervening Commission order or public notice has issued.
   - Optionally obtain and archive primary PDFs for paywalled TIA-102 (`TIA-102.AABF`) and NXDN (`NXDN TS 1-A`) specifications if physical copies are desired in `sources/`.
   - Confirm whether proposed § 97.119(h)(3) should leave the controller log-retention period ("a reasonable period") open for NPRM comment or specify a concrete period (e.g., 30 days).
   - Review all changes, approve a clean commit/push to `main` (triggering GitHub Actions PDF/Pages workflows), and have qualified communications counsel review before filing with the FCC.
