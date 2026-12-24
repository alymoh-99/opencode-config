---
name: ctx-doctor
description: Check that context-mode is installed and working, as a table.
disable-model-invocation: true
---
Call the mcp__plugin_context-mode_context-mode__ctx_doctor or mcp_context-mode_ctx_doctor or mcp__context-mode__ctx_doctor or ctx_doctor tool and show its table to the user unchanged. If a row failed, list the fixes it names, in order.

DeepSeek Harness note (local adaptation): DSH runs context-mode as an MCP server with `--agent codex` only as a compatibility shim for project resolution. DSH is not an officially supported context-mode host, so the "D3 host config" row is expected to FAIL (there are no Codex MCP/hook entries, and DSH does not use them). Do not tell the user to run `context-mode setup --agents codex` to fix D3 in DSH, and do not edit Codex config. Report D3 as an expected limitation; the other rows are meaningful for DSH.
