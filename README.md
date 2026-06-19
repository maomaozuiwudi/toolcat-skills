# ToolCat Skills — 工具猫 AI Agent 技能包

[![GitHub](https://img.shields.io/badge/GitHub-maomaozuiwudi-181717?style=flat&logo=github)](https://github.com/maomaozuiwudi)

工具猫（ToolCat）系列产品的 **AI Agent 技能包**集合。每个技能包是一个 `SKILL.md` 文件，兼容 AgentSkills / Hermes / OpenClaw / SkillHub 等 AI Agent 框架。

## 产品列表（21个技能包）

| # | 名称 | 产品 | 描述 | GitHub |
|---|------|------|------|--------|
| 1 | `pdfzhushou` | PDF助手 | PDF文档处理与转换（合并/拆分/OCR/水印等9项功能） | [↗](https://github.com/maomaozuiwudi/pdfzhushou) |
| 2 | `clipmate` | ClipMate | 剪贴板增强管理工具 | [↗](https://github.com/maomaozuiwudi/clipmate) |
| 3 | `cipanqingdaofu` | 磁盘清道夫 | 磁盘空间清理优化工具 | [↗](https://github.com/maomaozuiwudi/cipanqingdaofu) |
| 4 | `fanyixiaozhushou` | 翻译小助手 | 多语言翻译工具（OCR/划词/输入三种模式） | [↗](https://github.com/maomaozuiwudi/fanyixiaozhushou) |
| 5 | `noteguard` | 笔记守 | AI内容合规检查工具 | [↗](https://github.com/maomaozuiwudi/noteguard) |
| 6 | `yijianzhongmingming` | 一键重命名 | 批量文件重命名工具 | [↗](https://github.com/maomaozuiwudi/yijianzhongmingming) |
| 7 | `zhaopianyinsiqingli` | 照片隐私清理 | 图片隐私信息（EXIF/GPS）清除工具 | [↗](https://github.com/maomaozuiwudi/zhaopianyinsiqingli) |
| 8 | `zhuomianbianqian` | 桌面便签 | 桌面便签提醒工具 | [↗](https://github.com/maomaozuiwudi/zhuomianbianqian) |
| 9 | `file-organizer` | 文件整理助手 | 文件智能分类整理工具 | [↗](https://github.com/maomaozuiwudi/file-organizer) |
| 10 | `screenshot-assistant` | 截图助手 | 屏幕截图与编辑工具 | [↗](https://github.com/maomaozuiwudi/screenshot-assistant) |
| 11 | `bifeng` | 笔锋 | 小红书AI写作助手 | [↗](https://github.com/maomaozuiwudi/bifeng) |
| 12 | `xiaohongshu-account-booster` | 小红书起号助手 | 自动化账号运营与内容采集 | [↗](https://github.com/maomaozuiwudi/xiaohongshu-account-booster) |
| 13 | `xiaohongshu-account-nurture` | 小红书养号助手 | 账号权重提升与日常维护 | [↗](https://github.com/maomaozuiwudi/xiaohongshu-account-nurture) |
| 14 | `CrossBorderCalc` | 出海算盘 | 跨境电商利润计算器 | [↗](https://github.com/maomaozuiwudi/CrossBorderCalc) |
| 15 | `ai-lexicon-search` | AI词库 | AI相关词汇查询工具 | [↗](https://github.com/maomaozuiwudi/ai-lexicon-search) |
| 16 | `paper-search` | 论文秒搜 | 多平台学术论文搜索引擎 | [↗](https://github.com/maomaozuiwudi/paper-search) |
| 17 | `content-factory` | 内容工厂 | 小红书内容批量生产工具 | [↗](https://github.com/maomaozuiwudi/content-factory) |
| 18 | `shuxi` | 舒喜 | CSV/Excel可视化数据分析工具 | [↗](https://github.com/maomaozuiwudi/shuxi) |
| 19 | `tusu` | 图诉 | 批量图片处理工具 | [↗](https://github.com/maomaozuiwudi/tusu) |
| 20 | `redguard` | RedGuard | 店铺运营监控与风险预警系统 | [↗](https://github.com/maomaozuiwudi/redguard) |
| 21 | `seedcopy` | SeedCopy | 商品信息复制与批量管理工具 | [↗](https://github.com/maomaozuiwudi/seedcopy) |

## 技能格式

每个技能包是一个目录，内含 `SKILL.md` 文件，格式如下：

```yaml
---
name: skill-name
version: 1.0.0
description: 简短描述
tags: [tag1, tag2, toolcat]
metadata:
  requires:
    - windows
    - exe
  config:
    download_url: https://github.com/maomaozuiwudi/repo/releases
    repo: maomaozuiwudi/repo
---
# 技能名称

## Description
详细说明...

## When to Use
适用场景...

## How to Use
使用方法...

## Features
功能列表...

## Examples
使用示例...

## Download
下载链接...
```

## 如何使用

在 Hermes/OpenClaw/SkillHub 等 Agent 框架中，将对应产品的 `skills/<product>/SKILL.md` 导入或引用即可。

## 许可证

所有技能包引用自 [maomaozuiwudi](https://github.com/maomaozuiwudi) 旗下的 MIT 开源项目。
