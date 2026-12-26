# vusiif Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for **vusiif** Windows CLI & AI agent tools.

## Quick Install

```powershell
scoop bucket add vusiif https://github.com/vusiif/scoop-bucket

# Install rgc-cli (Rust cross-platform screen capture CLI & MCP server)
scoop install vusiif/rgc-cli

# Install wgc-cli (~185 KB native Windows Graphics Capture CLI, IPC & MCP server)
scoop install vusiif/wgc-cli
```

## Available Apps

| App | Binary | Description | Repository |
|---|---|---|---|
| `rgc-cli` | `rgc-cli.exe` | Pure-Rust screen capture CLI, persistent `--stdio` pipe & 8-tool MCP server (SoM + UIA, privacy redaction, template matching, WebP/GIF recording) | [vusiif/rgc-cli](https://github.com/vusiif/rgc-cli) |
| `wgc-cli` | `wgccli.exe` | ~185 KB zero-dependency native C++20/WinRT WGC window capture CLI, cross-session named-pipe IPC & MCP stdio server | [vusiif/wgc-cli](https://github.com/vusiif/wgc-cli) |

## Updating

```powershell
scoop update
scoop update rgc-cli wgc-cli
```
