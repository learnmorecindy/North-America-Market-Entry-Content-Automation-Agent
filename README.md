# 北美出海内容全流程自动化 Agent

一套面向全行业北美出海品牌的 8 步内容全流程自动化工作流——从竞品情报到 PDF 项目报告，一键跑通。

## 核心价值

- **从调研到交付全自动化**：传统人工 1-3 天 → Agent 十几分钟
- **全行业可复用**：不绑定品类，消费电子/家居/户外/美妆/SaaS 即插即用
- **北美原生内容质量**：内置平台合规、社区文化、审美标准，输出天然比泛泛之作更贴合本地
- **流程可沉淀可迭代**：经验固化为标准流水线，任意品牌、任意品类随时套用

## 工作流（8-Step Pipeline）

| Step | Skill | 任务 |
|------|-------|------|
| 1 | `ads-competitor` | 竞品广告情报分析 — 扫描 Google/Meta/TikTok/Amazon 竞品策略 |
| 2 | `marketing-cross-border-ecommerce-skill` | 英文本地化文案生成 — Amazon Listing + 社媒帖文 |
| 3 | `marketing-seo-specialist` | 英文内容 SEO 优化 — 关键词集群 + Meta/Schema 优化 |
| 4 | `marketing-reddit-community-builder` | Reddit 社区内容策划 — 原生种草帖 + 合规指南 |
| 5 | `ads-creative` | 广告创意质控审核 — 合规检测 + 同质化/疲劳分析 |
| 6 | `ads-landing` | 落地页/详情页优化 — 移动端体验 + 信任信号 |
| 7 | `frontend-design` | 页面视觉设计规范 — 配色/字体/UI 组件/北美审美 |
| 8 | `pdf-exporter` | PDF 报告整合 — 全流程交付物自动合并为专业报告 |

## 目录结构

```
├── na-market-entry-workflow.md              # 主调度 Skill
├── ads-competitor.md                        # Step 1
├── marketing-cross-border-ecommerce-skill.md # Step 2
├── marketing-seo-specialist.md              # Step 3
├── marketing-reddit-community-builder.md    # Step 4
├── ads-creative.md                          # Step 5
├── ads-landing.md                           # Step 6
├── frontend-design.md                       # Step 7
├── pdf-exporter.md                          # Step 8
├── CLAUDE.md                                # Agent 项目级配置
├── README.md                                # 本文件
└── output/                                  # 交付物输出目录
```

## 实测案例

以韶音（Shokz）OpenSwim Pro 2 骨传导游泳耳机跑通全流程，产出 25 页完整北美出海营销方案，涵盖竞品格局、英文 Listing、SEO 优化、Reddit 社区内容、创意审核、落地页优化、视觉规范和执行路线图。

## 安装使用

1. 克隆本项目到 `~/.claude/skills/` 或任意 Claude Code 项目目录
2. 向 Agent 发送指令：
```
以「你的产品名」为测试产品，执行北美出海内容全流程 Agent 工作流。
```
3. Agent 自动按 Step 1-8 顺序执行，交付物输出到 `output/` 目录

## License

MIT
