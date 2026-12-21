# CanonSeal MCP Server & Agent Skills

**100% air-gapped local forensic archive + 26-tool MCP server** for PDFs, emails (`.eml` / `.mbox`), Word/Excel/CSV files, transcripts (`.srt` / `.vtt`), and AI chat exports.

Zero cloud uploads. No API keys. Runs locally over stdio (`canon mcp`) against an encrypted SQLite + FTS5 archive with deterministic 4-tier word citations (`F0001.P001.S001.W001`), SHA-256 + BLAKE3 provenance, and hybrid Ed25519 + ML-DSA-65 signed preservation bundles.

- **Interactive Browser Demo:** [canonseal.com](https://canonseal.com)
- **MCP Documentation:** [canonseal.com/local-mcp-document-search](https://canonseal.com/local-mcp-document-search)
- **License (Polar.sh):** [Buy CanonSeal — $149 USD one-time](https://buy.polar.sh/polar_cl_A2UV1mbSTh7EMm2krS3rleTdKiTOr4TKus6ug0w2Gu2) (perpetual v1.x license; automatic volume discounts at checkout: **$119/seat** for 6–19 seats, **$99/seat** for 20+ seats)

---

## Quick Start

### 1. Install the `canon` binary

Download the native `canon` binary and desktop app for macOS, Windows, or Linux at [canonseal.com](https://canonseal.com).

### 2. Connect via MCP

#### Claude Desktop, Cursor, Windsurf, or Antigravity

Add this to your MCP configuration (`claude_desktop_config.json`, `.cursor/mcp.json`, Windsurf `mcp_config.json`, or Antigravity MCP settings):

```json
{
  "mcpServers": {
    "canonseal": {
      "command": "canon",
      "args": ["mcp"],
      "env": {
        "CANON_DB": "/path/to/case-alpha.db"
      }
    }
  }
}
```

> Omit `env` to use the default vault at `~/.local/share/canon/canon.db`. For Argon2id + XChaCha20-Poly1305 encrypted vaults, add `"CANON_VAULT_PASSPHRASE": "..."` to `env`. You can also pass `["mcp", "--db", "/path/to/case-alpha.db"]` in `args`.

#### Claude Code

```bash
claude mcp add canonseal -- canon mcp
# Or target a specific vault:
claude mcp add canonseal -- canon mcp --db ~/vaults/case-alpha.db
```

### 3. Install Agent Skills (optional)

```bash
npx skills add fallsky-labs/canonseal-skills
```

Included skills:
- **`canonseal`** (`skills/canonseal/SKILL.md`): Full 26-tool `canon mcp` and CLI reference for search, word-level citations (`F.P.S.W`), annotations, redaction, and signed preservation bundles.
- **`canonseal-vault`** (`skills/canonseal-vault/SKILL.md`): Lean lookup and multi-hop digging workflow for fast windowed reads across local `.txt`, `.md`, PDF, email, and chat archives without blowing up model context.

---

## Complete MCP Tool Reference (26 Tools)

Exact tool names exposed by `canon mcp` (`tools/list`), grouped by workflow.

### Orient, Ingest & Search (4)

| Tool | Purpose |
| :--- | :--- |
| `canon_stats` | Inspect coverage: indexed records by source, taxonomy tags, date span, tracked source files, OCR-needed PDFs, and recent preservation runs. |
| `canon_ingest` | Recursively ingest a local file or folder (PDF, `.eml`/`.mbox`, `.docx`/`.xlsx`/`.csv`, `.srt`/`.vtt`, text/Markdown, AI chats) with SHA-256 + BLAKE3 provenance, optional `tags`, `ocr_cmd`, and `transcribe_cmd`. |
| `canon_search` | Offline SQLite FTS5 BM25 search supporting natural language, `"exact phrases"`, or `#id` lookup with `source`, `tag`, `role`, `after`, `before`, and `limit` filters. |
| `canon_dig` | Multi-query convergence search (2–10 probes in one call); ranks records by `convergence_count` and returns best page/timestamp locators, centered excerpts, and SHA-256 prefixes. |

### Read & Cite (4)

| Tool | Purpose |
| :--- | :--- |
| `canon_read` | Context-safe windowed reader for `#id` using `match_query` (± `context_blocks`), 1-based `block_start`/`block_end`, `user_only`, `max_chars`, `redact`, and `include_attachments`. |
| `canon_coords` | Return deterministic `tok_v1` 4-tier `File.Page.Sentence.Word` coordinates (`F0001.P001.S001.W001`) and unique 8-char `word_id` tags for a record. |
| `canon_resolve_word` | Resolve a globally unique 8-char base36 `word_id` (e.g. `3hauie38` or `#3hauie38`) to its exact record, 4-tier coordinate, forensic citation, and word text. |
| `canon_export_markdown` | Render a record as clean Markdown (verbatim or regex-masked via `none`/`secrets`/`pii`/`all`). Ignores coordinate `#redact` pins; use `canon_bates_export` to burn out pinned spans. |

### Tag, Annotate & Link (5)

| Tool | Purpose |
| :--- | :--- |
| `canon_tags` | Assign manual tag codes to a record (`action: "set"`) or run offline heuristic auto-tagging across untagged records (`action: "auto_tag"`). |
| `canon_taxonomy` | Manage the controlled tag taxonomy: `list`, `upsert`, `delete`, or load a preset (`default` \| `discovery`). |
| `canon_annotations` | `list`, `create`, or `delete` standoff annotations pinned to single or span 4-tier coordinates (`coord`, optional `coord_end`, `tag_name`, `color_hex`, `style`, `note`). |
| `canon_highlights` | `list`, `upsert`, or `delete` lexical word color highlight rules across the vault or a file scope. |
| `canon_links` | `list`, `create`, or `delete` typed pinpoint links (`contradicts`, `corroborates`, `cites`) between two 4-tier coordinates. |

### Forensics & Production (8)

| Tool | Purpose |
| :--- | :--- |
| `canon_duplicates` | Cluster exact and near-duplicate records using 64-bit SimHash (`max_hamming`, default `8`). |
| `canon_diff` | Compute a word-level diff between `left_id` and `right_id`. |
| `canon_regex_sweep` | Vault-wide regex sweep using presets (`ssn`, `iban`, `phone`, `ipv4`, `email`, `case_number`, `all`) or a custom regex. |
| `canon_email_threads` | Reconstruct RFC 5322 email threads and bound attachments, or tag an entire thread family via `tag_family_id` + `tag`. |
| `canon_timeline` | Build the sorted Auto-Chronology timeline of dated records and pinned standoff annotations. |
| `canon_metadata_xray` | Inspect forensic PDF metadata (Creator/Producer, ModDate gaps, `%%EOF` revisions) or email SMTP `Received` hops. |
| `canon_privilege_log` | Generate a Bates-numbered Privilege Log CSV (`kind: "privilege_log"`) or Citation Dossier Markdown (`kind: "citation_dossier"`). |
| `canon_bates_export` | Export a Bates-stamped copy of a record with pinned `#redact` coordinates destructively burned out. |

### Preservation, Audit & Lock (5)

| Tool | Purpose |
| :--- | :--- |
| `canon_preserve` | Run a watchlist preservation scan, log it in SQLite, and optionally write a bundle (`preservation-manifest.json`, `REPORT.md`, redacted `records/`, hash-verified `originals/`) plus `ocr_needed_exceptions`. |
| `canon_verify` | Verify SHA-256 / BLAKE3 chain-of-custody integrity of all tracked source files on disk (`verified`, `modified`, `missing`, `uploaded_only`, `ocr_needed`). |
| `canon_patch` | `export` or `import` an offline `.canon-notes.json` annotation patch bound to file SHA-256 hashes. |
| `canon_vault_lock` | Check encryption status (`status`), configure passphrase (`set_passphrase`), verify immutable SHA-256 audit chain (`audit_verify`), or create/verify hybrid-signed Merkle commitments (`audit_commit` / `audit_verify_commit`). |
| `canon_audit_log` | Inspect recent immutable hash-chained custody audit log entries alongside chain verification status. |

---

## Licensing & Support

- **Perpetual v1.x License:** [$149 USD one-time on Polar.sh](https://buy.polar.sh/polar_cl_A2UV1mbSTh7EMm2krS3rleTdKiTOr4TKus6ug0w2Gu2) (1–5 seats; 1 named user, up to 2 devices per seat)
- **Volume Discounts (automatic at checkout):** $119/seat for 6–19 seats · $99/seat for 20+ seats
- **Try in browser:** [canonseal.com](https://canonseal.com)
- **Support:** [support@canonseal.com](mailto:support@canonseal.com)
