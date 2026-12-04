<div align="center">

# BXBot

**Translate X (Twitter) posts into Chinese and sync them to Bilibili**

**English** | [简体中文](README_zh-CN.md)

[![License](https://img.shields.io/badge/License-CC%20BY--SA%204.0-B96C00?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-2F1B15?style=flat-square)](#quick-start)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20Linux%20%7C%20macOS-5C3A21?style=flat-square)](#quick-start)

[Features](#features) · [Quick Start](#quick-start) · [Commands](#commands) · [Configuration](#configuration) · [License](#license)

</div>

<br>

## Features

- Text-only posts are published as Bilibili text dynamics.
- Image posts are published as Bilibili image dynamics.
- Video posts are uploaded as Bilibili videos, marked as reposts with the original tweet link.
- Uses an OpenAI-compatible API for translation and content filtering.
- Does not require the paid Twitter API.

```text
Fetch X posts -> Filter -> LLM translate & classify -> Download media -> Publish to Bilibili -> SQLite dedupe
```

The first run only records the current cursor without backfilling history. Failed publishes are retried automatically, and polling pauses briefly if Bilibili triggers rate limits.

## Quick Start

Requires **Python 3.11+**, a Bilibili account, an LLM API key, and optionally X cookies and `ffmpeg` (for video covers).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m bxbot init
```

Set the target X account in `config.yaml` and `LLM_API_KEY` in `.env`, then sign in and run diagnostics:

```powershell
.\.venv\Scripts\python.exe -m bxbot login-bili
.\.venv\Scripts\python.exe -m bxbot login-x
.\.venv\Scripts\python.exe -m bxbot doctor
```

Test a single pass without publishing:

```powershell
.\.venv\Scripts\python.exe -m bxbot once --dry-run
```

Start continuous polling:

```powershell
# Windows
run.bat

# Linux / macOS
.venv/bin/python -m bxbot run
```

## Commands

| Command | Purpose |
| :--- | :--- |
| `python -m bxbot init` | Generate `config.yaml`, `.env`, and `data/` |
| `python -m bxbot login-bili` | Sign in to Bilibili via QR code |
| `python -m bxbot login-x` | Import X cookies |
| `python -m bxbot doctor` | Check config, LLM connectivity, credentials, and SQLite state |
| `python -m bxbot once --dry-run` | Run one pass without publishing |
| `python -m bxbot once --tweet-id ID` | Replay a specific tweet |
| `python -m bxbot run` | Poll continuously on the configured interval |

## Configuration

See `config.example.yaml` for the full template. Secrets belong in `.env` (`config.yaml`, `.env`, and `data/` are gitignored).

<details>
<summary>Key configuration options, tests & repository structure</summary>

### Key Options

| Key | Description |
| :--- | :--- |
| `target.handle` | Target X account handle without `@` |
| `twitter.backend_order` | Fetcher backends and fallback order |
| `twitter.proxy` | Proxy used when X access is unstable |
| `llm.*` | OpenAI-compatible endpoint, model, and fallback policy |
| `filter.*` | Keyword and LLM content filtering rules |
| `translate.mode` | Translated only, original only, or bilingual |
| `bilibili.*` | Video category, tags, publish interval, and per-run cap |
| `poll.interval_seconds` | Polling interval in seconds (default `600`) |

### Tests & Structure

```powershell
$env:PYTHONUTF8 = "1"
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

```text
bxbot/      Main application
tests/      Unit tests
docs/       Bilibili API reference docs
```

</details>

> [!NOTE]
> Both Bilibili publishing and X fetching rely on unofficial interfaces and may need updates when upstream endpoints change. `bilibili-api-python` is version-pinned—run tests before upgrading. Always credit original authors and follow platform rules and local laws when reposting.

## License

Released under [CC BY-SA 4.0](LICENSE). Attribution is required, and derivative works must be shared under the same license. Third-party dependencies and referenced materials remain under their respective licenses.
