# ![InKCre Agent Skills](.github/banner.svg)

[English](README.md) · **简体中文**

**用编码助手参与 [InKCre](https://github.com/InKCre) 开发？** 这里列出各仓库维护的指引和技能。可选的 Codex 安装脚本会影响当前用户的所有项目。

[查阅目录](catalog.json) · [阅读通用指引](global/AGENTS.md) · [查看安装脚本](install.sh) · [参与维护](AGENTS.md)

想让 AI 助手读取你的笔记、邮件和书签，请看 [MCP 接入指南](https://inkcre.dev/guide/sinks/chatgpt)。

## 安装通用指引

检出并审阅你准备使用的提交，再在仓库根目录执行以下命令。

```bash
./install.sh
./install.sh --check
```

脚本将 `~/.codex/AGENTS.md` 链接到本仓库的 [`global/AGENTS.md`](global/AGENTS.md)。已有其他文件或链接时会拒绝覆盖。更新时审阅并切换到新提交，回退时切换到旧提交，之后重启 Codex。

## 查找技能

[目录](catalog.json)记录技能归属和交付方式。共享文档技能由 [InKCre/docs](https://github.com/InKCre/docs) 维护，`ui-web` 技能随 [`@inkcre/ui-web`](https://github.com/InKCre/ui) 发布。当前仓库尚未收录可独立安装的共享技能，列出技能时结果为空。

```bash
npx skills add InKCre/agent-skills --list
```

技能安装默认作用于当前项目。将来有共享技能时，可按[英文版安装示例](README.md#skills)选择范围，自动化环境请固定已审阅的提交。

## 参与维护

仓库专用的命令和规则由各仓库维护。至少两个仓库需要相同的可执行指引、分别维护容易产生分歧时，再考虑把它加入 `skills/`。新仓库可以参考[模板](templates)。提交前请读[维护要求](AGENTS.md)，检查目录格式，并在临时用户目录内验证安装脚本。
