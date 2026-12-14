# ai-agent-skills

个人收集与备份的 AI Agent Skills 仓库，主要用于存放下载并配置在 Gemini / Antigravity（`~/.agents/skills/`）中的全局 skills。

## 包含的 Skills

| Skill | 路径 | 说明 |
| --- | --- | --- |
| `codex-commander` | [`skills/codex-commander`](skills/codex-commander/SKILL.md) | Antigravity 作为主架构师/指挥官，通过官方 `codex exec` / `resume` / `review` 编排 OpenAI Codex CLI 执行开发、重构、测试与审查。 |
| `find-skills` | [`skills/find-skills`](skills/find-skills/SKILL.md) | 通过 Skills CLI（`npx skills`）与 skills.sh 发现、评估并安装社区开放 Agent Skills。 |
| `tabbit` | [`skills/tabbit`](skills/tabbit/SKILL.md) | 通过本机安装的 Tabbit Browser CLI（`tabbit-cli`）执行隔离的 Playwright 浏览器导航、交互与可视化验证（含多站点 Playbooks）。 |
| `ultimate-prompt-engineer` | [`skills/ultimate-prompt-engineer`](skills/ultimate-prompt-engineer/SKILL.md) | 编写、优化、精简、审阅、诊断、迁移与评测各类 AI 提示词与 Agent 指令（含任务设计、评测迭代、模型适配参考）。 |

## 安装与使用

### 方式一：使用 Skills CLI 安装

```bash
# 安装全部 skills 到全局目录
npx skills add jingruizheng28-hub/ai-agent-skills -g

# 仅安装单个 skill（示例）
npx skills add jingruizheng28-hub/ai-agent-skills@codex-commander -g
```

### 方式二：手动复制到本地全局目录

将 `skills/` 下需要的目录复制到 `~/.agents/skills/`（Windows 为 `C:\Users\<用户名>\.agents\skills\`）即可生效。

## 说明与致谢

- `skills/tabbit` 依赖本机已安装的 Tabbit Browser 及 `tabbit-cli`，其中部分站点 playbook 的上游开源归属与 MIT 协议保留在 [`skills/tabbit/playbooks/NOTICE.md`](skills/tabbit/playbooks/NOTICE.md)。
