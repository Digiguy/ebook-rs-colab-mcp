# ebook-rs-colab-mcp

Reusable, **DRM-free only** Google Colab template for [**`SV-stark/ebook-rs`**](https://github.com/SV-stark/ebook-rs) (`v0.23.1`) — pure-Rust multi-format eBook engine with Readium CFI locators, Okapi BM25 RAG chunking, and a built-in 18-tool MCP server (`2024-11-05` JSON-RPC over `stdio` or HTTP POST `/api/mcp`).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digiguy/ebook-rs-colab-mcp/blob/main/ebook_rs_readium_mcp_colab.ipynb)

Direct launch URL: `https://colab.research.google.com/github/Digiguy/ebook-rs-colab-mcp/blob/main/ebook_rs_readium_mcp_colab.ipynb`

## What's Inside
- **Top `<INSERT_YOUR_XXXX_XXXX_HERE>` placeholder table** (including `Drive Path - <YOUR_DRIVE_TO_SAVE INTO>`).
- **Verified `v0.23.1` Linux `x86_64` prebuilt binary** (`ebook-rs-x86_64-unknown-linux-gnu.tar.xz`, SHA-256 `b30620540ff4a39dc00ee7e0783a5825076c3378f8eeaa6ae629d1908b7e8625`) with `uname -m` check and `--version`/`--help` smoke check.
- **Commented Rust `1.92+` (`edition = "2024"`) source-build fallback** for ARM64 or custom forks.
- **DRM-free EPUB smoke test** (`parse --json`, `validate --json`, `search --json`) with auto-generated sample fallback.
- **`ebook-rs serve` HTTP POST `/api/mcp`** launcher with `--sandbox-root` and a **fresh runtime bearer token** (never commit or reuse exposed credentials).
- **Optional ephemeral tunnel cell** (`cloudflared` or `ngrok`) commented out by default.

## Notes
- Strictly **DRM-free only** — no DRM-stripping or bypassing code.
- `ebook-rs` serves MCP `2024-11-05` over `stdio` or single-shot HTTP POST `/api/mcp` (**no SSE**). For Gemini Connected Apps / Enterprise (Streamable HTTP `2025-03-26+` + OAuth 2.0), place a thin `FastMCP` adapter in front of `/api/mcp` on Cloud Run or a persistent host.
