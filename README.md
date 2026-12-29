# Manuscript Revision Response

面向计算机科学与相关工程领域的论文修订和审稿回复 Skill。从审稿意见出发，把稿件修改、验证证据和逐条回复对应起来。

## 适用范围

- 机器学习、计算机视觉、自然语言处理、多模态学习等实验型论文。适合核对数据划分、训练配置、基线、消融实验和指标。
- 软件工程、系统、数据库、人机交互等技术论文。可按研究设计替换证据清单，例如用系统日志、性能基准、用户研究记录或统计分析。
- 期刊返修、会议 rebuttal、转投前修订。先确认能否在当前阶段修改稿件，以及回复对象和格式限制。
- 支持 LaTeX 和 Word 工作流。编译、修订标记、截图和投稿包按目标刊会要求选用。

本 Skill 可用于组织其他学科的修订工作。临床试验、伦理审批、专业统计和学科特定报告准则需要另行核对。

## 安装

在论文项目目录运行以下命令。需要 Node.js 和 npm 提供的 `npx`。不指定 `-a` 时，可以在安装器中选择客户端。

```bash
npx skills add zhangqiaoer/manuscript-revision-response --skill manuscript-revision-response
```

已确定客户端时，运行对应的一行。默认安装到当前项目，个人全局安装可追加 `-g`。安装到已有同名 Skill 的位置前，请先确认是否要替换。

```bash
npx skills add zhangqiaoer/manuscript-revision-response --skill manuscript-revision-response -a codex
npx skills add zhangqiaoer/manuscript-revision-response --skill manuscript-revision-response -a claude-code
npx skills add zhangqiaoer/manuscript-revision-response --skill manuscript-revision-response -a cursor
npx skills add zhangqiaoer/manuscript-revision-response --skill manuscript-revision-response -a opencode
```

其他客户端可从安装器菜单选择，或查看 [Vercel Skills 支持列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) 获取对应的 agent ID。

## 手动安装与调用

下载或克隆本仓库，将完整的 `manuscript-revision-response/` 文件夹放入对应的项目级目录。确认 `SKILL.md` 与 `references/` 在同一层。保留 `agents/openai.yaml` 可提供 Codex 界面元数据。

| 客户端 | 手动安装的项目目录 | 调用方式 |
| --- | --- | --- |
| Codex | `.agents/skills/` | 在提示词中选择或输入 `$manuscript-revision-response`。 [Codex 调用示例](https://developers.openai.com/blog/eval-skills) |
| Claude Code | `.claude/skills/` | 输入 `/manuscript-revision-response`，后接本轮任务。可用 `/skills` 检查是否已加载。 [Claude Code Skills](https://code.claude.com/docs/en/skills) |
| Cursor | `.agents/skills/` | 打开论文项目，在 Agent 对话中按名称要求使用此 Skill。 [Cursor 安装目录](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) |
| OpenCode | `.opencode/skills/` | 在对话中明确要求加载 `manuscript-revision-response`。OpenCode 通过 `skill` 工具加载。 [OpenCode Skills](https://opencode.ai/docs/skills/) |

可在任一客户端使用这条提示词。

> 请使用 manuscript-revision-response 处理 Reviewer 2 的第 3 条意见。核对实验记录，修改相关段落，并草拟英文逐条回复。

向助手提供审稿意见和当前稿件。涉及方法或结果时，可附代码、配置、日志或表格。也可以仅核对已有回复和最终 PDF 的页码，或在定稿后生成干净稿与标记稿。编译 LaTeX、渲染 Word 和裁剪 PDF 需要客户端具备相应工具及文件访问权限。

兼容性说明以 [Agent Skills 规范](https://agentskills.io/specification)、安装器和各客户端文档为依据。仓库已核对入口元数据和引用文件，尚未逐客户端完成端到端测试。

## 目录

- [SKILL.md](SKILL.md) · 主流程和回复结构
- [证据核对](references/evidence-and-replies.md) · 方法、实验和论断
- [文件同步](references/artifact-sync.md) · 编译、修订标记和交付
- [界面配置](agents/openai.yaml) · Skill 名称和调用提示
