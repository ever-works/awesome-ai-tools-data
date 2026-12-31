## Overview

ward (`ward-audit`) is a read-only Rust CLI that audits local Claude Code (`~/.claude/projects`) and OpenAI Codex (`~/.codex/sessions`) JSONL session logs on macOS. It reports secret file reads, macOS Keychain access, external network uploads, and destructive shell commands without modifying files or making network calls.

## Key capabilities

- 100% local and read-only (`ward audit`) with zero telemetry or network requests
- Automatic secret value masking (`[masked]`) in terminal, JSON, and `--share` Markdown reports
- Available via Homebrew (`brew install whereisdw/ward/ward`), `crates.io` (`cargo install ward-audit`), `cargo binstall`, `aqua`/`mise`, Claude Code plugin, OpenAI Codex plugin, and Raycast Store

## Access and pricing

Open-source under the MIT license at [https://github.com/whereisdw/ward](https://github.com/whereisdw/ward) and [https://whereisdw.github.io/ward/](https://whereisdw.github.io/ward/).
