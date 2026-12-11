# ECFS Research Workflow

Read this before searching for prior filings, orders, or comments in a docket — i.e. any
time `AGENTS.md`'s "Prior attempts and adverse authority get surfaced, not buried" standard
is actually being carried out.

The FCC's Electronic Comment Filing System (ECFS) is the primary way to find prior
petitions, comments, and orders in a docket, and to confirm no pending or resolved filing
already addresses the exact request being drafted.

- **Use the `Reid-n0rc/fcc-ecfs-mcp` MCP server for ECFS searches** (configured in
  `.mcp.json` using the local checkout at `/Users/reidcrowe/Documents/GitHub/fcc-ecfs-mcp/dist/index.js`
  or installed via `/plugin install Reid-n0rc/fcc-ecfs-mcp`). It talks directly to the
  official FCC ECFS Public API using `ECFS_API_KEY` from its own `.env` (never committed)
  and exposes `ecfs_search_filings`, `ecfs_get_filing`, `ecfs_search_proceedings`,
  `ecfs_get_download_plan`, `ecfs_search_documents`, `ecfs_list_inboxes`, `ecfs_raw_request`,
  and `ecfs_download_document` (which retrieves PDFs via headless Chrome into
  `~/Downloads/ecfs`).
  - Verify every citation directly against the downloaded PDF in `sources/` before
    citing it in `PETITION.md` or `STRATEGIC_ANALYSIS.md`.
- **Fallback: the official ECFS Public API** (`https://publicapi.fcc.gov/ecfs/`),
  documented at `https://www.fcc.gov/ecfs/help/public_api`. Requires a free API key
  (register via the link on that page). Useful endpoints: `/filings` (search by
  `proceedings.name`, `q`, `date_received`, etc.), `/filing/{id_submission}`,
  `/proceedings`. Prefer `sort=date_received,ASC` when trying to find the earliest filing
  in a docket (i.e., what originally opened it).
- **Fallback: browser automation against the ECFS web UI** (`fcc.gov/ecfs/search/...`).
  Automated `curl`/`WebFetch`-style access to `fcc.gov` is commonly blocked by bot
  protection; a real browser session (e.g., Claude in Chrome) generally works where a bare
  HTTP client does not. This is slower and more manual than the API, but requires no key.
- **Always get the ECFS filing-detail permalink** (`https://www.fcc.gov/ecfs/search/
  search-filings/filing/<submission id>`) for anything cited that is itself an ECFS filing,
  and include it in the citation per `FORMATTING.md`'s citation conventions.
- When searching for "has anyone asked for this before," search by proceeding number *and*
  do a full-text search for the specific proposal — docket titles are often generic
  ("Amendment of Part XX Rules...") and won't surface a narrow request buried in someone
  else's comments. Read the order that resolved the docket, not just its title, to see
  whether it actually ruled on the specific point at issue.
