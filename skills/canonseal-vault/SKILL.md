---
name: canonseal-vault
description: "Search, dig across, ingest, verify, and preserve local records (TXT, Markdown, PDFs, emails, Word/Excel docs, transcripts, AI chats) in a CanonSeal vault using the `canon` CLI or built-in `canon mcp` server. Use when the user asks to search their vault, investigate documents/transcripts/emails, find converging evidence across files, or generate SHA-256 preservation bundles."
---

# CanonSeal Vault — Fast Offline Lookup, Multi-Hop Digging & Preservation

`canon` is the single-binary Rust engine behind **CanonSeal** (**https://canonseal.com**), backed by SQLite + FTS5 BM25 + optional local cosine embeddings, stable 6-char base36 `#id`s, and SHA-256/BLAKE3 chain-of-custody hashing.

- **Get CanonSeal:** https://canonseal.com (macOS, Windows, Linux)
- **Default DB:** `$CANON_DB` or `~/.local/share/canon/canon.db` (override any command with `--db <path>`)
- **Prefer MCP tools** (`canon_stats`, `canon_search`, `canon_dig`, `canon_read`, `canon_preserve`, `canon_verify`, `canon_ingest`) when the `canonseal` MCP server is connected; otherwise run the identical CLI commands below with `--json`.

## Recommended Agent Digging Loop (Never Blow Up Context)

1. **Orient first:**
   ```bash
   canon stats --json
   ```
   Check available sources (`pdf`, `email`, `transcript`, `docx`, `sheet`, `doc`, `claude`, `chatgpt`, `hermes`, `claude-code`, `codex`), tags, date span, and any `ocr_needed_files`.

2. **Search fast (multiple probes, never guess once):**
   ```bash
   canon search '"exact phrase"' --json -n 15
   canon search "topic keywords" --source pdf --tag contract --json -n 15
   ```
   Or run a multi-probe convergence dig in one call:
   ```bash
   canon ask "what did he say about the vendor override and escrow account" --no-llm --json
   ```
   *(When using MCP, call `canon_dig` with `queries: ["\"exact phrase\"", "synonym", "entity"]` to get cross-query convergence in one round-trip.)*

3. **Read windowed slices (never dump a 150-page PDF or giant log blindly):**
   ```bash
   # Jump directly to matching pages/timestamps (±1 neighbor block)
   canon show #w6f2xf --match "escrow account" --context 1 --max-chars 12000 --json

   # Or paginate explicitly (1-based inclusive)
   canon show #w6f2xf --blocks 1..8 --max-chars 16000 --json
   ```
   Always cite claims inline with exact `[#id @ locator]` (e.g., `[#w6f2xf @ 00:07:01]`, `[#abc123 @ p.14]`).

4. **Follow 2nd-hop leads:**
   When a read reveals new codewords, contract IDs, people, or organizations, immediately launch a follow-up `canon search` / `canon_dig` for those newly discovered terms across the rest of the archive to establish convergence of evidence.

5. **Freeze & verify evidence when asked to preserve:**
   ```bash
   canon preserve \
     --name "Preservation Hold" \
     --term '"offshore escrow"' \
     --term '"vendor override"' \
     --redact pii \
     --copy-originals \
     --out ./preservation-bundle \
     --json

   canon verify --json
   ```
   Disclose any `ocr_needed_exceptions` reported in the manifest. Never claim absence across scanned image-only PDFs that lack a text layer.

## Ingesting New Files / Folders

```bash
canon ingest /path/to/case-folder --tag case-name --json
# Optional hooks for scanned PDFs or video/audio files:
canon ingest /path/to/folder --ocr-cmd "pdftotext {file} -" --transcribe-cmd "bark-transcribe {file}" --json
```

Supports `.txt`, `.md`, `.pdf`, `.eml`, `.mbox`, `.docx`, `.xlsx`, `.csv`, `.srt`, `.vtt`, plus Claude / ChatGPT / Hermes / Claude Code / Codex exports.

## Wiring Native MCP (`canon mcp`)

- **Claude Code:**
  ```bash
  claude mcp add canonseal -- canon mcp --db /path/to/canon.db
  ```
- **Antigravity / Claude Desktop / Cursor (`mcp_config.json`):**
  ```json
  {
    "mcpServers": {
      "canonseal": {
        "command": "canon",
        "args": ["--db", "/path/to/canon.db", "mcp"]
      }
    }
  }
  ```
