---
name: canonseal
description: Search, dig, cite, annotate, redact, produce Relativity .dat/.opt bundles, and cryptographically preserve PDFs (with uncapped hybrid OCR), emails (.eml/.mbox/.msg/.pst), Office files (.docx/.xlsx/.pptx/.doc/.xls/.rtf/.odt/.ods/.odp/.csv), images (EXIF+OCR), recursive archives (.zip/.tar/.tar.gz), transcripts (.srt/.vtt), and AI chat exports inside a local encrypted CanonSeal archive using the 29-tool `canon mcp` server or `canon` CLI.
---

# CanonSeal Agent Guide (`SKILL.md`)

**No API keys. No Ollama setup. Zero cloud uploads.**

Point Claude Code, Cursor, Codex, Antigravity, or any MCP/CLI-capable agent at this file (`https://canonseal.com/SKILL.md` or your local bundled `SKILL.md`) and connect `canon mcp`. CanonSeal runs strictly locally over stdio against your encrypted SQLite + FTS5 archive, returning narrow context-safe excerpts with deterministic word-level citations and SHA-256 + BLAKE3 provenance.

- **Default vault:** `$CANON_DB` (or `~/.local/share/canon/canon.db`)
- **Explicit vault:** pass `--db /path/to/case.db`
- **Encrypted vaults:** set `CANON_VAULT_PASSPHRASE` in the process environment before launching `canon mcp` or CLI commands
- **MCP protocol:** JSON-RPC 2.0 over stdio (`stdout` is strictly reserved for protocol frames)
- **Inline response cap:** set `CANON_MCP_MAX_BYTES` (`2048..=65536`, default `16384`) to keep tool replies valid JSON and safely inside host truncation limits (automatically preserves `canon_read` pagination and `canon_preserve` `ocr_needed_exceptions`)

---

## 1. One-Line Setup

### Auto-Configure Any Supported Harness (`canon install-mcp`)
```bash
# Preview configs (and recommended CANON_MCP_MAX_BYTES inline budgets) for all 7 harnesses
canon install-mcp

# Merge cleanly into a host config (creates a .bak backup first)
canon install-mcp --harness claude-code --apply
# Supported: claude-code, antigravity, cursor, codex, opencode, hermes, claude-desktop
```

### Claude Code
```bash
claude mcp add canonseal -- canon mcp
# Or target a specific vault:
claude mcp add canonseal -- canon mcp --db ~/vaults/case-alpha.db
```

### Generic MCP Config (`mcp_config.json` / Cursor / Claude Desktop / Codex)
```json
{
  "mcpServers": {
    "canonseal": {
      "command": "canon",
      "args": ["mcp", "--db", "/path/to/case-alpha.db"],
      "env": {
        "CANON_VAULT_PASSPHRASE": ""
      }
    }
  }
}
```
> Omit `CANON_VAULT_PASSPHRASE` (or the `env` block) if the vault is not passphrase-locked.

---

## 2. Quick CLI Commands

```bash
# Ingest a file or folder recursively (PDF, EML, MBOX, DOCX, XLSX, CSV, SRT/VTT, TXT/MD, AI chats)
canon ingest ./case-files --tag matter-04
# Optional hooks for scanned PDFs or audio/video:
canon ingest ./case-files --ocr-cmd "pdftotext {file} -" --transcribe-cmd "bark-transcribe {file}"

# Activate an offline perpetual license key (no phone-home, Ed25519 + ML-DSA-65 verified locally)
canon license activate "CANONSEAL2..."
canon license status --json

# Lock / unlock a vault at rest (Argon2id + XChaCha20-Poly1305)
CANON_VAULT_PASSPHRASE="your-strong-passphrase" canon lock
CANON_VAULT_PASSPHRASE="your-strong-passphrase" canon unlock

# Import AI chat exports directly (auto-detected: Claude, ChatGPT, Hermes, Claude Code, Codex, OpenCode, Cursor, Pi/omp, T3 Code)
canon import ./opencode.db
canon import ./state.vscdb
canon import ./pi-session.jsonl
canon import ./statev2.sqlite

# Compute chunked full-document embeddings for hybrid BM25 + vector search
canon embed --provider ollama --model nomic-embed-text

# Verified online backups, tamper-refusing restore, and external rollback anchor
canon backup --dest ./backups --dest /Volumes/Offsite --keep 7
canon restore ./backups/<snapshot-dir>
canon anchor --update
canon anchor   # fails loudly on rollback; set CANON_ANCHOR_KEY_FILE for HMAC-SHA256 mode

# Verify tracked source files on disk or a signed preservation bundle
canon verify
canon verify --bundle ./hold-04

# Optional air-gapped local LLM investigator (Ollama / llama-server on loopback; evidence wrapped in per-render boundary tags)
canon ask "offshore wire transfers" --preserve-out ./hold-04 --redact pii
```

---

## 3. Context-Safe Agent Digging Loop

Never dump entire PDFs, mailbox exports, or long chat transcripts into model context. Follow this 5-step loop:

1. **Orient**
   - Call `canon_stats` (CLI: `canon stats --json`).
   - Check total indexed records by source (`pdf`, `email`, `transcript`, `docx`, `sheet`, `claude`, `chatgpt`, etc.), active tags, date bounds, `ocr_needed` PDFs, and recent preservation runs.
2. **Multi-Probe Search**
   - Use `canon_dig` with 2–10 related probes (exact quoted phrases, codewords, entity names, invoice IDs) to rank records by `convergence_count` in one call.
   - Use `canon_search` for targeted single-query BM25 lookups, direct `#id` fetches, or strict `source` / `tag` / `role` / `after` / `before` filters.
3. **Windowed Reads & Exact Citations**
   - Call `canon_read` with `match_query` and `context_blocks: 1` (CLI: `canon show #id --match "term" --context 1`) — or paginate with `block_start` / `block_end` and stay inside `max_chars` (default `16000`).
   - Call `canon_coords` when you need deterministic 4-tier word coordinates (`F0042.P003.S011.W007`) and 8-char `word_id` tags (`#3hauie38`).
   - **Always cite** records using `[#id @ locator]` (for example `[#w6f2xf @ p.3]` or `[#w6f2xf @ 00:14:22]`) and 4-tier coordinates (`F0042.P003.S011.W007`) where precision matters.
4. **2nd-Hop Convergence**
   - Extract new leads surfaced in step 3 (aliases, shell companies, bank references, contract numbers, timestamps, codewords).
   - Run a second `canon_dig` pass across all sources to catch cross-document corroboration or contradictions; record findings with `canon_annotations` and `canon_links` (`corroborates`, `contradicts`, `cites`).
5. **Preserve & Verify (Disclose Exceptions)**
   - Call `canon_preserve` to freeze watchlist hits into an audit-logged, hybrid Ed25519 + ML-DSA-65 signed bundle (`preservation-manifest.json`, `REPORT.md`, redacted `records/`, optional hash-verified `originals/`).
   - Call `canon_verify` to confirm SHA-256 / BLAKE3 integrity of tracked source files.
   - **Always disclose `ocr_needed_exceptions`** (and any `modified`, `missing`, or password-protected files) reported by `canon_stats`, `canon_preserve`, or `canon_verify`. Never imply an unreadable file was searched cleanly.

---

## 4. Complete MCP Tool Reference (29 Tools)

Exact tool names exposed by `canon mcp` (`tools/list`), grouped by workflow. Tools marked `(Pro)` require an activated license key.

### Orient, Ingest & Search (5)
| Tool | Purpose |
| :--- | :--- |
| `canon_stats` | Inspect coverage: indexed records by source, taxonomy tags, date span, tracked source files, OCR-needed PDFs, and recent preservation runs. |
| `canon_ocr_status` | Inspect local OCR toolchain availability (`tesseract`, `pdftoppm`, `pdftotext`, `pdfinfo`, `gs`, installed languages, and setup hints). |
| `canon_ingest` | Recursively ingest a local file or folder (PDF with uncapped hybrid OCR, `.eml`/`.mbox`/`.msg`/`.pst`, `.docx`/`.xlsx`/`.pptx`/`.doc`/`.xls`/`.rtf`/`.odt`/`.ods`/`.odp`/`.csv`, images with EXIF+OCR, recursive `.zip`/`.tar`/`.tar.gz`, `.srt`/`.vtt`, text/Markdown, or AI chat/harness exports) with SHA-256 + BLAKE3 provenance and optional `tags`, `ocr_cmd`, `ocr_max_pages`, `ocr_lang`, `ocr_dpi`, and `transcribe_cmd`. |
| `canon_search` | Offline SQLite FTS5 BM25 + litigation search supporting natural language, `"exact phrases"`, `#id` lookup, proximity (`w/N`, ordered `pre/N`, `not w/N`, `NEAR/N`), wildcards (`*`, `?`), OCR-resilient fuzzy (`term~1`, `term~2`), Porter stemming (`stem:word`, `mode:stem`), nested Boolean (`AND`/`OR`/`NOT`/`()`), and inline filters (`from:`, `to:`, `subject:`, `ext:`, `has:attachment`, `date:`, `tag:`, `source:`). |
| `canon_dig` | Multi-query convergence search (2–10 probes in one call); ranks records by `convergence_count` and returns best page/timestamp locators, centered excerpts, and SHA-256 prefixes. |

### Read & Cite (4)
| Tool | Purpose |
| :--- | :--- |
| `canon_read` | Context-safe windowed reader for `#id` using `match_query` (± `context_blocks`), 1-based `block_start`/`block_end`, `user_only`, `max_chars` (auto-capped under `CANON_MCP_MAX_BYTES` to keep valid JSON and pagination), `redact`, and `include_attachments`. |
| `canon_coords` | Return deterministic `tok_v1` 4-tier `File.Page.Sentence.Word` coordinates (`F0001.P001.S001.W001`) and unique 8-char `word_id` tags for a record. |
| `canon_resolve_word` | Resolve a globally unique 8-char base36 `word_id` (e.g. `3hauie38` or `#3hauie38`) to its exact record, 4-tier coordinate, forensic citation, and word text. |
| `canon_export_markdown` | Render a record as clean Markdown (verbatim or regex-masked via `none`/`secrets`/`pii`/`all`). Ignores coordinate `#redact` pins — use `canon_bates_export` to burn out pinned spans. |

### Tag, Annotate & Link (5)
| Tool | Purpose |
| :--- | :--- |
| `canon_tags` | Assign manual tag codes to a record (`action: "set"`) or run offline heuristic auto-tagging across untagged records (`action: "auto_tag"`). |
| `canon_taxonomy` | Manage the controlled tag taxonomy: `list`, `upsert`, `delete`, or load a preset (`default` \| `discovery`). |
| `canon_annotations` | `list`, `create`, or `delete` standoff annotations pinned to single or span 4-tier coordinates (`coord`, optional `coord_end`, `tag_name`, `color_hex`, `style`, `note`). |
| `canon_highlights` | `list`, `upsert`, or `delete` lexical word color highlight rules across the vault or a file scope. |
| `canon_links` | `list`, `create`, or `delete` typed pinpoint links (`contradicts`, `corroborates`, `cites`) between two 4-tier coordinates. |

### Forensics & Production (10)
| Tool | Purpose |
| :--- | :--- |
| `canon_duplicates` | Cluster exact and near-duplicate records using 64-bit SimHash (`max_hamming`, default `8`) (Pro). |
| `canon_diff` | Compute a word-level diff between `left_id` and `right_id` (Pro). |
| `canon_regex_sweep` | Vault-wide regex sweep using presets (`ssn`, `iban`, `phone`, `ipv4`, `email`, `case_number`, `all`) or a custom regex (Pro). |
| `canon_email_threads` | Reconstruct RFC 5322 email threads and bound attachments, or tag an entire thread family via `tag_family_id` + `tag` (tagging requires Pro). |
| `canon_timeline` | Build the sorted Auto-Chronology timeline of dated records and pinned standoff annotations. |
| `canon_metadata_xray` | Inspect forensic PDF metadata (Creator/Producer, ModDate gaps, `%%EOF` revisions) or email SMTP `Received` hops (Pro). |
| `canon_privilege_log` | Generate a Bates-numbered Privilege Log CSV (`kind: "privilege_log"`) or Citation Dossier Markdown (`kind: "citation_dossier"`) (Pro). |
| `canon_bates_export` | Export a Bates-stamped copy of a record with pinned `#redact` coordinates destructively burned out, as `format: "text"` (default) or `format: "pdf"` (court-ready rendered PDF with black redaction boxes, optional `visual_redactions`, `flatten_raster`, `confidentiality_label`, and recommended `out_path` to avoid inline byte-budget truncation) (Pro). |
| `canon_produce_loadfile` | Export a court-ready Relativity `.dat` + Opticon `.opt` eDiscovery production bundle (`IMAGES/` Bates PDFs, `TEXT/`, `NATIVES/` for unredacted records only, and SHA-256/BLAKE3 `PRODUCTION_MANIFEST.json`) (Pro). |
| `canon_import_loadfile` | Import an opposing-counsel Relativity `.dat` / Opticon `.opt` (or CSV/TSV) production into the vault, preserving `BEGDOC`/`ENDDOC`/`BEGATTACH`/`ENDATTACH` metadata and SHA-256/BLAKE3 hashes. |

### Preservation, Audit & Lock (5)
| Tool | Purpose |
| :--- | :--- |
| `canon_preserve` | Run a watchlist preservation scan, log it in SQLite, and optionally write a bundle (`preservation-manifest.json`, `REPORT.md`, redacted `records/`, hash-verified `originals/`) plus `ocr_needed_exceptions`. |
| `canon_verify` | Verify SHA-256 / BLAKE3 chain-of-custody integrity of all tracked source files on disk (`verified`, `modified`, `missing`, `uploaded_only`, `ocr_needed`). |
| `canon_patch` | `export` or `import` an offline `.canon-notes.json` annotation patch bound to file SHA-256 hashes (Pro). |
| `canon_vault_lock` | Check encryption status (`status`), configure passphrase (`set_passphrase`), verify immutable SHA-256 audit chain (`audit_verify`), create/verify hybrid-signed Merkle commitments (`audit_commit` / `audit_verify_commit`), or update/verify the external rollback-detection anchor (`anchor_update` / `anchor_verify`). |
| `canon_audit_log` | Inspect recent immutable hash-chained custody audit log entries alongside chain verification status. |

---

## 5. Safety & Accuracy Rules

- **Never fabricate citations.** Only cite `#id`, page/timestamp locators, `F.P.S.W` coordinates, or SHA-256 prefixes returned directly by CanonSeal tools.
- **Keep redactions distinct.** Pattern redaction (`redact: "pii" | "secrets" | "all"`) in `canon_read`, `canon_preserve`, and `canon_export_markdown` applies regex masking only. To destructively burn out pinned `#redact` coordinates, use `canon_bates_export`.
- **Report exceptions explicitly.** Whenever `ocr_needed_exceptions`, `modified`, or `missing` appear in tool output, list them clearly alongside your findings.
