# 北美出海内容全流程自动化 Agent

## 项目概述

本项目包含 9 个 Claude Code Skill（1 个主调度 + 8 个执行 Skill），构成北美市场出海内容全流程自动化工作流。覆盖从竞品分析到最终 PDF 报告生成的完整营销内容生产链路。

## Skill 工作流

当用户请求执行北美出海内容全流程时，按以下顺序运行：

1. `ads-competitor` → 竞品广告情报分析
2. `marketing-cross-border-ecommerce-skill` → 英文本地化文案生成
3. `marketing-seo-specialist` → 英文内容 SEO 优化
4. `marketing-reddit-community-builder` → Reddit 社区内容策划
5. `ads-creative` → 广告创意质控审核
6. `ads-landing` → 落地页 / 详情页优化
7. `frontend-design` → 页面视觉设计规范
8. `pdf-exporter` → PDF 报告整合

每步产出交付物到 `output/` 目录后，再进入下一步。全部完成后自动触发 Step 8。

## 通用规则

- 所有交付物写入 `output/` 目录
- 英文内容必须适配北美用户习惯（美式拼写、北美运动社区原生表达）
- 所有文案需规避中式英语和文化禁忌
- 使用具体数据代替空泛形容词
- 保留各 Skill 的专业框架和模板结构
