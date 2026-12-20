# CanonSeal Agent Skills

Agent skills for [CanonSeal](https://canonseal.com), an offline encrypted archive and local search engine for PDFs, emails, spreadsheets, transcripts, and AI chat exports.

## Included skills

- **`canonseal`** (`skills/canonseal/SKILL.md`): Full 26-tool `canon mcp` and CLI reference for search, word-level citations (`F.P.S.W`), annotations, redaction, and signed preservation bundles.
- **`canonseal-vault`** (`skills/canonseal-vault/SKILL.md`): Lean lookup and multi-hop digging workflow for fast windowed reads across local `.txt`, `.md`, PDF, email, and chat archives without blowing up model context.

## Install

```bash
npx skills add fallsky-labs/canonseal-skills
```

Or connect CanonSeal directly over MCP:

```bash
claude mcp add canonseal -- canon mcp
```

Get the `canon` binary and desktop app at [canonseal.com](https://canonseal.com) (macOS, Windows, Linux).
