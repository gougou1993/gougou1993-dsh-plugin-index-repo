# gougou1993 的 DSH 插件索引

![图标](icon.png)

[![DSH](https://img.shields.io/badge/DeepSeek%20Harness-插件索引-blue)](https://github.com/deepseek-ai/deepseek-harness)
[![plugins](https://img.shields.io/badge/插件数-8-green)](index.json)

面向 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的个人插件索引（format 1），收录 `gougou1993` 自行开发的插件，可作为 DSH 插件市场的自定义索引源。

[English](README.md) | 中文

## 用作索引源

DSH 0.2.1+：打开「插件 → 发现 → 索引源」，添加：

```
https://raw.githubusercontent.com/gougou1993/gougou1993-dsh-plugin-index-repo/main/index.json
```

添加后，「发现」页和 `plugin_market` 智能体工具会搜索同一份索引。

## 收录的插件

| 插件 | 版本 | 简介 |
|---|---|---|
| `@oakzhong/dsh-redis-client` | 1.3.6 | Redis 客户端：连接管理、键值浏览与只读 Agent 工具 |
| `@oakzhong/dsh-mysql-client` | 1.3.3 | MySQL 客户端：多查询标签、SQL 执行、库用户管理与只读 Agent 工具 |
| `@oakzhong/dsh-sticky-notes` | 1.1.29 | 轻量便签面板：归档、废纸篓与 Agent 工具 |
| `@oakzhong/dsh-tree-new-bee-api-client` | 1.4.0 | 类 Postman 接口调试工具：集合、环境与 Agent 工具 |
| `@oakzhong/dsh-off-duty` | 1.0.12 | 定时下班提醒：动画效果与打卡日历 |
| `@oakzhong/dsh-file-manager` | 1.1.3 | 工作区文件管理：浏览、预览、编辑与文件/文件夹操作 |
| `@oakzhong/dsh-income-tax` | 1.0.3 | 个税计算器：按月/累计预扣与年度汇算 |
| `@oakzhong/dsh-json-editor` | 1.0.3 | JSON 编辑器：格式化、校验、树形浏览与导入导出 |

## 格式说明

`index.json` 采用 DSH format-1 目录格式：顶层 `title` / `metadata.categories` / `updated`；每个条目包含 `name`、`title`、`description`、`author`、`icon`、`homepage`、`repository`、`metadata.category` 和 `versions`。插件截图从各插件自己的 `screenshots.json` 读取，不在此处重复存放。

每个新开发的插件在发布后都会按项目发布共识加入本索引。
