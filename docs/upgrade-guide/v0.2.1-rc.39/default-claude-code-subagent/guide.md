---
kind: upgrade-guide
description: "Claude Code delegation (subagent_claude_code) now ships in the base core instead of an optional provider bundle."
---

# Claude Code delegation is on by default

English | [中文](guide.zh.md)

## Change

`@deepseek-ai/dsh-subagent-claude-code` was an optional provider bundle: a base-backed profile registered `subagent` and `subagent_fork` only, and `subagent_claude_code` appeared after installing that bundle ([provider guide](../../../packages/subagent/subagent-claude-code/README.md)).

The base layer now inserts the provider and the `tool-subagent-claude-code` row itself, so every base-backed profile — Web, Desktop, headless, SDK, ACP — registers `subagent_claude_code` with no extra install. The provider still starts no process until a delegation runs, and Claude Code's own settings and authentication remain authoritative.

Every base install now pulls the Agent SDK and its platform payload. The largest disclosed payload (darwin-arm64) unpacks to roughly 325 MB, so install size and first-run disk use grow even for deployments that never delegate to Claude Code. A platform without a published payload keeps the provider dormant and fails the first delegation at the `query-start` boundary; it never falls back to a host `claude` executable.

## Migration

1. A profile that must not offer Claude Code delegation disables both base rows by id:

   ```yaml
   - id: subagent-claude-code
     disabled: true
   - id: tool-subagent-claude-code
     disabled: true
   ```

2. A profile that also selected the provider bundle on top of a base-backed core now carries duplicate rows. Remove either its own bundle selection or the base rows; keeping both mounts the provider twice.
3. Verify after restart: the model sees `subagent_claude_code` in its tool set, and a delegation on a platform without a payload reports `query-start` instead of starting a host CLI.