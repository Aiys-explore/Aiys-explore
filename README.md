[![AIYS Explore。基金运营本地工具一览：XB Workbench、Doc Mailer、JE Engine。](assets/aiys-explore.png)](https://aiys-explore.github.io/xb-workbench/)

# AIYS Explore

我做基金运营自动化、市场研究工具和 AI 工作台。把底稿、文档和流水做成可复核、可追溯的交付。

I build tools for fund operations, market research, and AI-assisted work.

**[打开三个系统的交互介绍 ↗](https://aiys-explore.github.io/xb-workbench/)**

## 近期重点项目 · Featured Projects

### Orbit

Windows 本地 AI Agent 状态胶囊与工作台，支持一键审批与跨 Agent MCP 协同（Claude Code / Codex / ZCode / MiniMax Code / DeepSeek Harness）。

Local-first Windows desktop HUD and workbench for AI coding agents, featuring an always-on-top status capsule, one-click approvals, and cross-agent MCP support.

[查看源码](https://github.com/Aiys-explore/orbit)

### Excelink

Windows 桌面版 Word 插件，按 `{{字段名}}` 关联 Excel 底稿，批量同步更新正文与表格，默认只读并支持按需受控回写。

Windows Word COM add-in that binds `{{field}}` placeholders to Excel workbooks for batch report updates and controlled write-back.

[查看源码](https://github.com/Aiys-explore/Excelink)

### FundHarbor

本地优先的私募基金运营工作台，覆盖出资通知、逐笔 Carry、会计凭证、合并报表与 LP 通知。

Local-first private capital operations workbench for Windows, covering capital calls, deal-by-deal carry, journal entries, consolidation, and LP notices.

[查看源码](https://github.com/Aiys-explore/fundharbor) · [在线演示 ↗](https://aiys-explore.github.io/fundharbor/)

### Meridian OMS

开源投资订单管理系统（OMS）模拟器，用同一本组合账追踪交易指令、组合风险、清算交收、现金预测与日终对账。

Open-source investment OMS simulator with one unified ledger for orders, portfolio risk, settlement, cash forecasts, and daily reconciliation.

[查看源码](https://github.com/Aiys-explore/meridian-oms) · [在线演示 ↗](https://aiys-explore.github.io/meridian-oms/)

### ELP365

AI 英语学习网站。

AI-powered English learning web app.

[打开网站 ↗](https://elp365.coze.site)

## 从底稿到交付

从 Excel 底稿到报告，从文件到 Outlook 草稿，从流水到会计凭证。截图中的报告数据、收件人和账套均为演示样例。

### XB Workbench · 审计出稿

**Word 模板 → Excel 取数 → 勾稽复核 → Word / PDF**

[![XB Workbench 的字段与 Check 页面。Harbor 演示样例的 12 个字段和 6 条通过规则。](assets/xb-workbench.png)](https://aiys-explore.github.io/xb-workbench/media/xb/checks.png)

[Windows 便携 ZIP ↓](https://github.com/Aiys-explore/xb-workbench/releases/download/v1.5.1-preview.1/XB-Workbench-1.5.1-preview.1-win64.zip) · [版本说明](https://github.com/Aiys-explore/xb-workbench/releases/tag/v1.5.1-preview.1) · [查看源码](https://github.com/Aiys-explore/xb-workbench) · [界面与操作 ↗](https://aiys-explore.github.io/xb-workbench/#xb)

- **模板和取数**　按产品与报告类型管理 Word 模板。扫描英文占位符，按 Field ID 匹配 input_data，并保留底稿来源。
- **出稿前 Check**　查看必填缺口、表内合计、主表与附注和跨期勾稽。事件沿用创建时选定的模板与规则。
- **章节预览**　在浏览器里改数或改字，保存后重跑 Check。通过后导出 Word，或生成精排 PDF。

### Doc Mailer · 文档分发

**收件人清单 → 专属水印与 AES-256 加密 → Outlook 草稿**

[![Doc Mailer 的邮件草稿总览，显示虚构收件人的草稿和附件复核区域。](assets/doc-mailer.png)](https://aiys-explore.github.io/xb-workbench/media/mail/review.png)

[Windows 便携 ZIP ↓](https://github.com/Aiys-explore/doc-mailer/releases/download/v3.9.18/doc-mailer_v3.9.18_portable.zip) · [版本说明](https://github.com/Aiys-explore/doc-mailer/releases/tag/v3.9.18) · [查看源码](https://github.com/Aiys-explore/doc-mailer) · [界面与操作 ↗](https://aiys-explore.github.io/xb-workbench/#mail)

- **按人处理附件**　从 Excel 或 CSV 导入收件人，为每人生成专属水印 PDF 和独立打开口令。
- **统一模板**　把 Word 合并、PDF 或已有附件放进同一事件，按业务字段生成邮件标题与正文。
- **逐封复核**　核对收件人、文字和附件后保存 Outlook 草稿，最终发送由使用者在 Outlook 完成。

### JE Engine · 会计凭证

**资金流水 → 分类与配对 → 制证复核 → JE / TB / SOI**

[![JE Engine 的凭证分录页面，展示合成账套生成的借贷分录。](assets/je-engine.png)](https://aiys-explore.github.io/xb-workbench/media/je/journal.png)

[Windows 便携 ZIP ↓](https://github.com/Aiys-explore/je-engine-public/releases/download/v0.1.0093-preview.1/JE-Engine-0.1.0093-preview.1-win64.zip) · [版本说明](https://github.com/Aiys-explore/je-engine-public/releases/tag/v0.1.0093-preview.1) · [查看源码](https://github.com/Aiys-explore/je-engine-public) · [界面与操作 ↗](https://aiys-explore.github.io/xb-workbench/#je)

- **导入与预处理**　将银行及券商流水按主体分流，核对分类、配对和科目。
- **生成凭证**　先检查拟生成的借贷分录，核实异常后确认保存，再查看凭证明细和来源。
- **账套报表**　支持日记账、试算平衡和投资明细等 Excel 输出。公开预览版可按统一期间导出多主体 JE 或 TB。

## 离线与普通 Windows 权限

Windows x64 便携包内置运行时。把完整 ZIP 解压到本人可写的文件夹，使用普通 Windows 账户启动，无需 Windows 管理员权限。下载一次后，可以把解压目录复制到离线电脑。

| 工作台 | 断网可用 | 本机软件与联网功能 |
| --- | --- | --- |
| **XB Workbench** | 扫描模板、导入 Excel、运行 Check、编辑章节和导出 Word。 | 精排 PDF 使用本机桌面 Word。Copilot 和云盘同步需要相应账户与网络。 |
| **Doc Mailer** | 导入收件人、预生成邮件内容、为已有 PDF 添加水印和加密。 | Word 合并及 Office 转 PDF 需要相应桌面应用。生成草稿使用已配置的经典桌面 Outlook，邮箱同步与发送需要联网。 |
| **JE Engine** | 导入本地流水、分类、制证、对账和 Excel 导出。 | 在浏览器访问本机工作台。应用里的账套管理员角色使用当前 Windows 账户运行。 |

## 其他作品

- [ETF 资金看板](https://github.com/Aiys-explore/etf-fund-flow-board)　用交易所份额变化与每日净值估算 ETF 净流入，查看盘中信号和历史走势。 [运行说明](https://github.com/Aiys-explore/etf-fund-flow-board#readme)
- [Plate · 笔记与 Agent 工作台](https://github.com/Aiys-explore/plate-workbench)　在同一工作台处理本地笔记和 Agent 任务。 [查看预览版](https://github.com/Aiys-explore/plate-workbench/releases)
- [私募基金运营研习手册](https://github.com/Aiys-explore/private-fund-operations-handbook)　用案例练习基金运营流程，从工作底稿、报告到复核。 [查看实操项目](https://github.com/Aiys-explore/private-fund-operations-handbook#动手完成三个运营项目)

## 试一个完整流程

用 Doc Mailer 把同一批文件分发给不同收件人。先用示例名单和 PDF 跑一遍，核对每份附件的收件人、水印和加密设置，再检查生成的 Outlook 草稿。

[查看案例](https://github.com/Aiys-explore/Aiys-explore/blob/main/case-studies/doc-mailer.md) · [下载样例](https://github.com/Aiys-explore/doc-mailer/tree/main/examples)
