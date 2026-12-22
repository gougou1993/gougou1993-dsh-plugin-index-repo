# gougou1993's DSH Plugin Index

![Icon](icon.png)

[![DSH](https://img.shields.io/badge/DeepSeek%20Harness-plugin%20index-blue)](https://github.com/deepseek-ai/deepseek-harness)
[![plugins](https://img.shields.io/badge/plugins-8-green)](index.json)

A personal plugin index (format 1) for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). It lists the self-developed plugins of `gougou1993` and can be added as a custom index source in the DSH plugin market.

English | [中文](README.zh.md)

## Use as an index source

On DSH 0.2.1+, open **Plugins → Discover → Index sources** and add:

```
https://raw.githubusercontent.com/gougou1993/gougou1993-dsh-plugin-index-repo/main/index.json
```

The Discover tab and the `plugin_market` agent tool then search the same entries.

## Included plugins

| Plugin | Version | Description |
|---|---|---|
| `@oakzhong/dsh-redis-client` | 1.3.6 | Redis client with connection management, key browsing and read-only agent tools |
| `@oakzhong/dsh-mysql-client` | 1.3.3 | MySQL client with query tabs, SQL execution, administration and read-only agent tools |
| `@oakzhong/dsh-sticky-notes` | 1.1.29 | Lightweight sticky notes panel with archive, trash and agent tools |
| `@oakzhong/dsh-tree-new-bee-api-client` | 1.4.0 | Postman-like API testing tool with collections, environments and agent tools |
| `@oakzhong/dsh-off-duty` | 1.0.12 | Scheduled off-work reminder with animations and check-in calendar |
| `@oakzhong/dsh-file-manager` | 1.1.3 | Workspace file manager: browse, preview, edit and manage files and folders |
| `@oakzhong/dsh-income-tax` | 1.0.3 | Income tax calculator with monthly, cumulative and annual modes |
| `@oakzhong/dsh-json-editor` | 1.0.3 | JSON editor with format, validate, tree view and import/export |

## Format

`index.json` follows the DSH format-1 catalog shape: top-level `title` / `metadata.categories` / `updated`, and each plugin entry carries `name`, `title`, `description`, `author`, `icon`, `homepage`, `repository`, `metadata.category` and `versions`. Plugin screenshots are read from each plugin's own `screenshots.json`, not stored here.

Every newly developed plugin is added here after release, following the project's publishing conventions.
