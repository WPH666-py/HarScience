---
kind: upgrade-guide
description: "Claude Code 委派（subagent_claude_code）现在随 base 核心提供，而不再只是可选提供方组合包。"
---

# Claude Code 委派默认开启

[English](guide.md) | 中文

## 变更

`@deepseek-ai/dsh-subagent-claude-code` 原本是可选的提供方组合包：基于 base 的 profile 只注册 `subagent` 与 `subagent_fork`，安装该组合包之后才出现 `subagent_claude_code`（[提供方指南](../../../packages/subagent/subagent-claude-code/README.md)）。

现在 base 层自己插入提供方行与 `tool-subagent-claude-code` 行，因此每个基于 base 的 profile——Web、Desktop、headless、SDK、ACP——都无需额外安装即可注册 `subagent_claude_code`。提供方在委派真正运行前仍不启动任何进程，Claude Code 自身的设置与身份验证仍是权威来源。

每次 base 安装现在都会拉取 Agent SDK 及其平台载荷。已披露的最大载荷（darwin-arm64）解包后约 325 MB，因此即使部署从不委派给 Claude Code，安装体积与首次运行的磁盘占用也会增加。没有发布载荷的平台会让提供方保持休眠，并在第一次委派时于 `query-start` 边界失败；它绝不会回退到宿主 `claude` 可执行文件。

## 迁移

1. 不提供 Claude Code 委派的 profile 按 id 关闭两条 base 行：

   ```yaml
   - id: subagent-claude-code
     disabled: true
   - id: tool-subagent-claude-code
     disabled: true
   ```

2. 同时在基于 base 的核心之上选择过该提供方组合包的 profile 现在会出现重复行。移除它自己的组合包选择或移除 base 行，二者只留一份；同时保留会重复挂载提供方。
3. 重启后验证：模型工具集里出现 `subagent_claude_code`；在没有载荷的平台上，委派会报告 `query-start`，而不是启动宿主 CLI。