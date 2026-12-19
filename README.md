# CCSpt 工具导航

给嵌入式软件同事使用的工具入口：找工具、下载试用、安装 skills、反馈问题。GitHub 的提交与合并可以由 AI 协助处理。

## 工具目录

| 应用软件 | AI Skills | 独立脚本 |
|---|---|---|
| 工程比较、合并等桌面工具 | 电机参数审核、温控逻辑核对 | 可单独运行的辅助脚本 |
| [正式软件](apps/README.md) · [试用软件](labs/apps/) | [浏览与安装 Skills](skills/README.md) | [正式脚本](scripts/README.md) · [试用脚本](labs/scripts/) |

## 应用推荐

### EmbedMerge · 嵌入式工程比较与合并

把两份工程的 C/H 代码、CS+ 配置、Simulink 模型及 MAT/Bus 数据差异放在同一个工作台里核对，支持文本逐块合并，并可结合 Codex / Claude Code 分析改动影响。

**Windows x64 · 试用版 0.11.5**

[查看介绍与截图](labs/apps/EmbedMerge/README.md) · [三分钟体验](labs/apps/EmbedMerge/README.md#三分钟体验一次) · [下载软件](https://github.com/chenchenz1235/CCSpt/releases/tag/embedmerge-v0.11.5)

首次使用建议在“新建比较”中勾选“创建独立副本”。模型与 MAT 数据比较需配置本机 MATLAB（不设年份白名单，仍依赖所需工具箱和许可证）；AI 辅助需安装并登录 Codex 或 Claude Code CLI。验证范围及已知限制见发布说明。

---

[提交自己的工具](CONTRIBUTING.md) · [反馈问题或建议](https://github.com/chenchenz1235/CCSpt/issues/new) · [全部发布记录](https://github.com/chenchenz1235/CCSpt/releases)

## 让 AI 安装 skills

把以下文字发给支持本地 skill 安装的 AI：

> 请读取 https://github.com/chenchenz1235/CCSpt 的 skills/README.md 和 skills/catalog.json，安装 default_install 中的正式 skills，解析依赖并保持相邻目录。按清单指定的源仓库、版本提交及路径安装，验证实际文件；已有同名安装先比较并备份，报告安装或更新结果。不要把总导航仓库当作一个 skill。

这里是导航，不是可直接安装的 skill。真实 skill 在索引指定的源仓库中独立维护；支持插件的宿主也可以使用源仓库的插件安装方式。

## Skill 推荐

### fct-production · 产线 FCT 工装编制

根据原理图、PCB 和基本功能正常的固件，分步确认检测项目与测试方案，沿用模板输出测试点表、测试流程、通信协议和软件修改指导；软件修改后的核对按需开展。适用于控制板、电机驱动板，不用于整机性能或老化验证。

**试用技能 · 含两份 XLSX 与一份 DOCX 清洁模板**

[查看介绍与安装方法](labs/skills/fct-production/README.md) · [技能说明](labs/skills/fct-production/SKILL.md)

此技能位于试用区，不加入正式 skills 的默认安装集合；具体工程的判限及软件修改需确认，实机验证由项目完成。

## AI 使用实践

[用脚本直连 Edge，让 AI 操作 OA](docs/guides/playwright-cdp-edge.md)：Playwright/CDP 专用 Edge 连接，替代原 MCP 默认方式。

[oa-control · OA 操作助手](labs/skills/oa-control/README.md)（试用）：通用查询、流程排查、研发日报填写；登录和正式发送前确认，项目多匹配时请用户选择，其他表单按验证逐步积累。

[oa-knowledge-base · SPB2 知识库助手](labs/skills/oa-knowledge-base/README.md)（试用），用于核对共享目录、提交测试资料、上传后回读校验及提供下载路径。

> 请读取 https://github.com/chenchenz1235/CCSpt/blob/main/docs/guides/playwright-cdp-edge.md ，帮我安装 OA Skill 和脚本，配置我的 OA 地址，使用 Edge 完成首次只读体验。

默认人工登录；需要离开电脑完成登录的人可自行参考可选的本机加密方法，不作为默认或推荐方式，启用与风险由使用者评估。

## 目录与状态

```text
CCSpt/
├── skills/       正式 skills 的目录、版本与安装来源
├── apps/         正式软件目录
├── scripts/      正式独立脚本目录
└── labs/         员工 DIY 与试用工具
    ├── skills/
    ├── apps/
    └── scripts/
```

`labs` 中的工具尚在试用，说明中列出验证范围与已知限制；正式区要求明确的用途、维护人、使用说明及必要验证。成熟工具发布到相应正式项目后，在导航中更新状态和链接，不复制多份源码。

本仓库公开可见。当前发布 EmbedMerge 试用软件包及导航文档，另有整理后的 EmbedMerge 开发源码供 DIY，没有导入个人任务数据、员工工程或整个原开发目录。软件包可能包含运行所需的脚本和资源，并非对源代码的保密封装。各工具的许可分别说明；公开可下载不等于已授予开源许可。

