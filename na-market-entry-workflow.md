---
name: na-market-entry-workflow
description: "Master orchestrator for the 8-step North American market entry content workflow. Execute sequentially to produce a complete marketing proposal for any product entering the NA market — from competitor analysis through PDF report generation."
user-invokable: true
---

# 北美出海内容全流程自动化 Agent

面向全行业北美出海品牌的 8 步内容全流程自动化工作流。

## 适用场景

任何需要布局北美市场的出海品牌，无论品类、无论渠道（Amazon / DTC / 社媒），均可复用。

## 工作流（8 步顺序执行）

按以下顺序依次调用每个 Skill，每步产出交付物后再进入下一步：

| Step | Skill | 核心任务 | 输出 |
|------|-------|----------|------|
| 1 | `ads-competitor` | 竞品广告情报分析 | 竞品格局报告 + 差距分析 |
| 2 | `marketing-cross-border-ecommerce-skill` | 英文本地化文案生成 | Amazon Listing + 社媒文案 |
| 3 | `marketing-seo-specialist` | 英文内容 SEO 优化 | SEO 方案 + 关键词集群 |
| 4 | `marketing-reddit-community-builder` | Reddit 社区内容策划 | 原生帖文 + 合规指南 |
| 5 | `ads-creative` | 广告创意质控审核 | 创意审核报告 + 修改清单 |
| 6 | `ads-landing` | 落地页 / 详情页优化 | 页面体验优化方案 |
| 7 | `frontend-design` | 页面视觉设计规范 | 配色 / 字体 / UI 规范 |
| 8 | `pdf-exporter` | PDF 报告整合 | 完整项目报告（final-project-report.md） |

## 使用方式

用户提供产品信息后，Agent 自动按 Step 1 → Step 2 → ... → Step 8 顺序执行，每步产出交付物到 `output/` 目录。

**启动指令**：
```
以「产品名」为测试产品，执行北美出海内容全流程 Agent 工作流。
```

## 目录结构

```
北美出海Agent-Skills/
├── na-market-entry-workflow.md          # 主调度 Skill（本文件）
├── ads-competitor.md                    # Step 1
├── marketing-cross-border-ecommerce-skill.md  # Step 2
├── marketing-seo-specialist.md          # Step 3
├── marketing-reddit-community-builder.md # Step 4
├── ads-creative.md                      # Step 5
├── ads-landing.md                       # Step 6
├── frontend-design.md                   # Step 7
├── pdf-exporter.md                      # Step 8
├── CLAUDE.md                            # 项目级 Agent 行为配置
├── README.md                            # GitHub 说明文档
└── output/                              # 所有交付物输出目录
```

## 全行业适配

本工作流不绑定任何单一品类。消费电子、家居、户外、美妆、SaaS 等全品类出海品牌均可零成本复用。核心逻辑：只要品牌需要北美市场的本地化内容、广告投放、社区运营和 SEO 布局，这套流水线就是即插即用的。
