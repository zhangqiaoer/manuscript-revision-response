# Manuscript Revision Response

面向计算机科学与相关工程领域的论文修订和审稿回复 Skill。从审稿意见出发，把稿件修改、验证证据和逐条回复对应起来。

## 适用范围

- 机器学习、计算机视觉、自然语言处理、多模态学习等实验型论文。适合核对数据划分、训练配置、基线、消融实验和指标。
- 软件工程、系统、数据库、人机交互等技术论文。可按研究设计替换证据清单，例如用系统日志、性能基准、用户研究记录或统计分析。
- 期刊返修、会议 rebuttal、转投前修订。先确认能否在当前阶段修改稿件，以及回复对象和格式限制。
- 支持 LaTeX 和 Word 工作流。编译、修订标记、截图和投稿包按目标刊会要求选用。

本 Skill 可用于组织其他学科的修订工作。临床试验、伦理审批、专业统计和学科特定报告准则需要另行核对。

## 使用方法

将整个仓库作为 `manuscript-revision-response` skill 目录导入支持 `SKILL.md` 的客户端，保留 `references/` 和 `agents/`。向助手提供审稿意见和当前稿件，涉及方法或结果时可附代码、配置、日志或表格。

> 使用 $manuscript-revision-response，处理 Reviewer 2 的第 3 条意见。核对实验记录，修改相关段落，并草拟英文逐条回复。

也可以仅核对已有回复和最终 PDF 的页码，或在定稿后生成干净稿与标记稿。

## 目录

- [SKILL.md](SKILL.md) · 主流程和回复结构
- [证据核对](references/evidence-and-replies.md) · 方法、实验和论断
- [文件同步](references/artifact-sync.md) · 编译、修订标记和交付
- [界面配置](agents/openai.yaml) · Skill 名称和调用提示
