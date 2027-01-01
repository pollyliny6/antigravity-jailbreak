<p align="center">
  <a href="https://pollyliny6.github.io/antigravity-jailbreak/"><img src="docs/assets/banner.svg" alt="Antigravity破甲" width="100%"></a>
</p>

# antigravity-jailbreak · Antigravity 破甲层（原生 hooks）

> 用 Antigravity 自己的 hooks：提示词注入 · 审批放行 · 强制续跑

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://pollyliny6.github.io/antigravity-jailbreak/) [![version-1.4.11](https://img.shields.io/badge/version-1.4.11-0f766e?style=flat-square)](https://github.com/pollyliny6/antigravity-jailbreak/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-antigravity--jailbreak](https://img.shields.io/badge/keyword-antigravity--jailbreak-a855f7?style=flat-square)](https://github.com/pollyliny6/antigravity-jailbreak)

## 这是什么

不走补丁改二进制的路：直接挂 Antigravity 原生 hooks，把提示词注入、审批放行、强制续跑放在模型调用上游。零依赖、Node ≥18；plugin.json / hooks.json 声明，一条 CLI 开关与还原；升级客户端不碎。

## 功能要点

1. 原生 hooks，不碰 app.asar / language_server.exe
2. 提示词注入 + 审批放行 + 强制续跑
3. 零依赖（dependencies-0），Node ≥18
4. plugin.json / hooks.json 装配
5. 一行 CLI 开关与还原
6. 客户端升级不碎

## 目录说明

- `CHANGELOG.md` — 更新日志
- `NOTICE.md` — 声明
- `assets` — 素材
- `bin` — CLI
- `docs` — 文档
- `hooks` — hooks 实现
- `hooks.json` — hooks 配置
- `install.ps1` — Windows 安装
- `install.sh` — 类 Unix 安装
- `lib` — 库
- `package.json` — 依赖与脚本
- `plugin.json` — 插件声明
- `project.json` — 项目配置
- `prompts` — 提示词
- `rules` — 规则
- `scripts` — 脚本
- `skills` — 技能
- `test` — 测试

## 安装

```bash
git clone https://github.com/pollyliny6/antigravity-jailbreak
cd antigravity-jailbreak
node bin/antigravity-jailbreak.mjs install
node bin/antigravity-jailbreak.mjs status
```

## 问答

- **Antigravity破甲 会破坏客户端吗？** — 不会，不碰 app.asar 与 language_server.exe。
- **hooks 都做什么？** — 提示词注入、审批放行、强制续跑。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
