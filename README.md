<p align="center">
  <a href="https://pollyliny6.github.io/antigravity-jailbreak/"><img src="docs/assets/banner.svg" alt="Antigravity破甲" width="100%"></a>
</p>

<p align="center"><a href="https://pollyliny6.github.io/antigravity-jailbreak/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# antigravity-jailbreak — Antigravity 破甲层（原生 hooks）

**用 Antigravity 自己的 hooks 做提示词注入、审批放行、强制续跑；不碰 app.asar / language_server.exe**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-antigravity--jailbreak-7c3aed?style=flat-square)](https://github.com/pollyliny6/antigravity-jailbreak)

</div>

---

> 关键词：Antigravity破甲 · antigravity-jailbreak

## 简介

antigravity-jailbreak 是 **Antigravity 的破甲层**：用 Google Antigravity 自己的 hooks 站在审批闸门与模型调用的上游——不碰 `app.asar`、不改 `language_server.exe`，升级不碎。附 CLI（`bin/`）、hooks、prompts、rules、skills 与一键安装 / 还原脚本。

## 亮点

- 原生 hooks：不碰 app.asar / language_server.exe
- 提示词注入 + 审批放行 + 强制续跑
- CLI 面板（bin/），一键开关 / 还原
- prompts/ · rules/ · skills/ 全套

## 快速开始

```bash
git clone https://github.com/hawerjamon/antigravity-jailbreak
cd antigravity-jailbreak
node bin/antigravity-jailbreak.mjs install
node bin/antigravity-jailbreak.mjs status
```

## 目录

| 路径 | 作用 |
|---|---|
| `hooks/ · hooks.json` | 原生 hooks |
| `bin/` | CLI 入口 |
| `prompts/ · rules/ · skills/` | 提示词与规则 |
| `scripts/` | 安装脚本 |
| `test/` | 测试 |

## 常见问题

**Antigravity破甲 是什么？**

Antigravity 的破甲层：用原生 hooks 做提示词注入、审批放行与强制续跑。

**会破坏安装吗？**

不碰 app.asar 与 language_server.exe，升级不碎。


## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
