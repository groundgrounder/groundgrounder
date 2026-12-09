# Hi, I'm groundgrounder

Building open-source, offline-first tools around plain local Markdown folders and terminal AI Agent workflows.

围绕纯本地 Markdown 文件夹，开发离线优先的开源笔记工具与终端 AI Agent 工作流工具。

---

## Projects

### [Hortus](https://github.com/groundgrounder/Hortus)

[Website][hortus-site] · [Releases][hortus-releases] · `AGPL-3.0-only`

[hortus-site]: https://groundgrounder.github.io/Hortus/
[hortus-releases]: https://github.com/groundgrounder/Hortus/releases

Offline, cross-platform native Markdown app. One Rust core powers **macOS 26.0+**, **Linux (GTK4)**, **Android**, and **iOS** with native system UI and no WebView.

- **Live Preview editing**: Opens folders in a centered reading column; double-click or press `⌘E` / `Ctrl+E` for Live Preview, in-place code block and table editing, or `⌘/` / `Ctrl+/` for Source Mode.
- **Mermaid diagrams**: Lays out 22 diagram types natively in Rust across all four apps and the CLI; oversized mindmaps and trees wrap into balanced columns at body text size.
- **Native LaTeX math**: Typesets inline (`$…$`) and display (`$$…$$`) formulas natively via RaTeX with bundled KaTeX fonts.
- **Companion plain-text files**: Opens existing Obsidian folders directly (ignoring `.obsidian`) without writing hidden state; desktop apps also edit `.txt`, `.yaml`, `.yml`, `.toml`, `.json`, `.csv`, and `.tsv` files.
- **Snapshot restore**: Built-in terminal tabs at the folder root take a copy-on-write snapshot before launching CLI Agents; inspect changes and restore by block, file, or full session.
- **Offline CLI**: Bundled `hortus` outputs structured JSON for search, backlinks, links, tags, outline, broken links, and Mermaid checks.
- **Offline MCP**: `hortus mcp` exposes 9 read-only tools plus `hortus://guide` over stdio with zero disk writes or network calls.

### [book-to-markdown](https://github.com/groundgrounder/book-to-markdown)

Open-source Agent Skill (`MIT`) for converting scanned PDFs, text-layer PDFs, and EPUBs into clean single-file Markdown with images, headings, and nested TOC.

- **EPUB route**: Extracts clean chapters, TOC, and images via `pandoc`.
- **Text-layer PDF route**: Runs local `marker` directly to preserve math and tables without OCR model cost.
- **Scanned PDF route**: Cross-checks `PaddleOCR-VL` against `pp_structurev3`, cropping disagreements for visual verification.
- **Verified scale**: Tested across 277 books (87,000+ pages), reducing whole-paragraph drop rate from 9.2% to 0% on scanned textbooks.

```bash
npx skills add groundgrounder/book-to-markdown -g
```

---

## Workflow

```text
PDF / EPUB books
   └─▶ book-to-markdown (clean local Markdown)
         └─▶ Terminal AI Agent (notes, exercises, large Mermaid maps)
               └─▶ Hortus (native reading, Live Preview, 22 Mermaid types, snapshot restore)
```

Everything stays in plain local Markdown folders. Open them in Hortus, Obsidian, VS Code, or any tool you prefer.
