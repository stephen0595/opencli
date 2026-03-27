# OpenCLI Chinese Docs Pack

This is a practical documentation pack for OpenCLI, organized for fast lookup and everyday use.

## Files

- [README.md](./README.md) — main entry
- [index-zh.md](./index-zh.md) — Chinese navigation page
- [index-cards.md](./index-cards.md) — card-style navigation page
- [supported-sites.md](./supported-sites.md) — full supported sites guide
- [cheatsheet.md](./cheatsheet.md) — compact cheat sheet
- [risk-matrix.md](./risk-matrix.md) — practical risk reference
- [CONTRIBUTING.md](./CONTRIBUTING.md) — maintenance notes

## High-frequency platform pages
- [Bilibili](./platforms/bilibili.md)
- [Twitter / X](./platforms/twitter.md)
- [Reuters](./platforms/reuters.md)
- [Doubao Web](./platforms/doubao.md)

## What this docs pack is for

- Quickly see what sites OpenCLI supports
- Understand whether login is needed
- Copy common commands without digging through long skill docs
- Use OpenCLI like a practical toolbox for content, news, research, and AI workflows

## Typical scenarios

### News
```bash
opencli reuters search "AI"
opencli bloomberg main --limit 10
opencli sinafinance news --limit 10 --type 6
```

### Tech / research
```bash
opencli gh repo list
opencli stackoverflow search "typescript"
opencli arxiv search "attention"
```

### AI tools
```bash
opencli doubao ask "Summarize this article"
opencli grok ask --prompt "Summarize today's AI news"
opencli cursor ask "Explain this repository structure"
```

### Entertainment / browsing
```bash
opencli bilibili hot --limit 10
opencli twitter trending --limit 10
opencli reddit hot --limit 10
```

## Browser prerequisites

For browser-based commands, you usually need:
- Chrome running
- Logged into the target site when required
- The **opencli Browser Bridge** extension installed

Useful diagnostics:
```bash
opencli list
opencli doctor
opencli validate
```

## Notes

This is not the official OpenCLI spec. It is a practical, human-friendly reference pack focused on speed and usability.
