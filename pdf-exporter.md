---
name: pdf-exporter
description: "Auto-merge all 7-step Agent deliverables into a single comprehensive PDF-ready project report with cover, ToC, and professional formatting — resume, portfolio, and client presentation ready."
user-invokable: true
workflow-position: 8
---

# PDF 合并与导出工具（简历/作品集专用）

## 在北美出海全流程工作流中的位置
本 Skill 是 **北美出海内容全流程 Agent 工作流** 的 **Step 8（最终步骤）**：
```
Step 1 竞品分析 → Step 2 文案生成 → Step 3 SEO优化 → Step 4 社区内容
→ Step 5 创意审核 → Step 6 落地页优化 → Step 7 视觉规范 → Step 8 PDF报告整合
```

## 功能
1. 自动读取 `output/` 文件夹中由 Agent 生成的 Step 1~7 全部输出文件
2. 按顺序合并为 **一份完整、结构化、排版美观的项目报告**
3. 包含统一封面、目录、章节标题、执行摘要、附录
4. 输出 `output/final-project-report.md` — 可直接在 VS Code 中一键导出为 PDF
5. 格式适配简历、作品集、面试展示、客户交付

## 合并的文件清单
| 文件 | 对应 Step | 报告章节 |
|------|----------|----------|
| COMPETITOR-INTELLIGENCE-REPORT.md | Step 1 | 第一章：竞品广告情报分析 |
| COMPETITIVE-GAPS.md | Step 1 | 第一章（附） |
| OPENSWSWIM-PRO2-EN-CONTENT-PACK.md | Step 2 | 第二章：英文本地化内容包 |
| OPENSWSWIM-PRO2-SEO-OPTIMIZATION.md | Step 3 | 第三章：SEO优化方案 |
| OPENSWSWIM-PRO2-REDDIT-CONTENT.md | Step 4 | 第四章：Reddit社区内容策划 |
| OPENSWSWIM-PRO2-CREATIVE-AUDIT.md | Step 5 | 第五章：创意质控审核报告 |
| OPENSWSWIM-PRO2-LANDING-OPTIMIZATION.md | Step 6 | 第六章：落地页/详情页优化 |
| OPENSWSWIM-PRO2-VISUAL-DESIGN-SPEC-ENHANCED.md | Step 7 | 第七章：页面视觉设计规范 |

## 输出格式
- 统一封面（产品名 + 副标题 + 日期 + 版本号）
- 目录（可跳转的内部链接）
- 执行摘要（1页浓缩核心发现和行动计划）
- 按 Step 1~7 顺序排列的完整章节
- 附录：执行路线图与优先级
- 页内分页标记（VS Code PDF 导出兼容）
- 无代码错误、无格式混乱、无 Markdown 语法问题

## 使用方式
用户说：
- "执行 Step 8，合并所有生成内容为最终 PDF 项目报告"
- "导出最终报告"
- "生成完整 PDF"

## VS Code 一键导出 PDF
1. 打开 `output/final-project-report.md`
2. 安装 VS Code 扩展：`Markdown PDF` (by yzane)
3. 按 `Ctrl+Shift+P` → 输入 `Markdown PDF: Export (pdf)`
4. 导出即得到格式精美的 PDF 文件

## 自动执行规则
- 当 Step 1~7 全部完成后，**自动触发 Step 8**
- 后续全流程执行时，Step 8 作为最后一步自动运行
- 每次生成报告都使用当前最新的 7 份交付文件
