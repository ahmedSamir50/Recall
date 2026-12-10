# Git hooks

Run once per clone:

```bash
git config core.hooksPath .githooks
```

`prepare-commit-msg` and `commit-msg` call hidden PowerShell once per commit and remove injected AI agent `Co-authored-by:` trailers (Antigravity, Gemini, Cursor, etc.) if any tool adds one.
