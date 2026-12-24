---
name: ctx-upgrade
description: Update context-mode to the latest release.
disable-model-invocation: true
---
DeepSeek Harness note (local adaptation): This DSH installation is managed through the DSH MCP manager, not through `context-mode setup`. Do not call the context-mode `ctx_upgrade` MCP tool here: it targets the compatibility `codex` host configuration and may try to rewrite Codex files that DSH does not use.

To update context-mode for DSH, run this in a shell:

```sh
npm install -g context-mode@latest
```

Then report the version printed by `context-mode --version` and say that DSH should be restarted (or its MCP server reloaded) before the new version takes effect. The npm package's bundled skills are not copied to `~/.dsh/skills` automatically, so tell the user to recopy `ctx-doctor`, `ctx-stats`, and `ctx-upgrade` from the new package if those changed. Verify afterwards with `/ctx-stats`.
