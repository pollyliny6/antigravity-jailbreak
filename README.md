<p align="center">
  <a href="https://pollyliny6.github.io/antigravity-jailbreak/"><img src="docs/assets/banner.svg" alt="Antigravity破甲" width="100%"></a>
</p>

# antigravity-jailbreak · Antigravity 破甲层（原生 hooks）

> 用 Antigravity 自己的 hooks：提示词注入 · 审批放行 · 强制续跑

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://pollyliny6.github.io/antigravity-jailbreak/)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-antigravity--jailbreak-0f766e?style=flat-square)](https://github.com/pollyliny6/antigravity-jailbreak)

## 它是什么

antigravity-jailbreak 不改 app.asar、不动 language_server.exe，而是挂 Antigravity 原生 hooks 到审批闸门和模型调用的上游；客户端升级也不碎。

## 为什么用它

1. 不碰安装包，升级不碎
2. hooks 注入提示词
3. 审批自动放行 + 强制续跑
4. CLI 一键开关 / 还原

## 安装

```bash
git clone https://github.com/pollyliny6/antigravity-jailbreak
cd antigravity-jailbreak
node bin/antigravity-jailbreak.mjs install
node bin/antigravity-jailbreak.mjs status
```

## 项目结构

- `hooks/ · hooks.json` — 原生 hooks
- `bin/` — CLI
- `prompts/ · rules/ · skills/` — 提示词与规则
- `test/` — 测试

## 问答

- **Antigravity破甲 会破坏客户端吗？** — 不会，不碰 app.asar 与 language_server.exe。
- **hooks 都做什么？** — 提示词注入、审批放行、强制续跑。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
