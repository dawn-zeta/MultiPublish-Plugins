# MultiPublish-Plugins

MultiPublish 插件仓库，托管内置平台与海外预设平台的插件 JSON 配置，以及供桌面端在线更新使用的插件 Release 资产。

## 目录结构

- `index.json`：插件索引，严格校验格式（`schemaVersion`、`generatedAt`、`plugins`）。
- `<plugin-id>.json`：各插件配置文件，`id` 与文件名一致：
  - 内置平台（v2 清单）：`bilibili`、`douyin`、`kuaishou`、`qqmedia`、`toutiao`、`weixin`、`xiaohongshu`
  - 海外预设平台：`tiktok`、`youtube-shorts`、`instagram-reels`

## Release 约定

MultiPublish 桌面端通过本仓库的 `releases.atom` 读取最新正式插件 Release（不调用 GitHub API、不依赖 raw.githubusercontent.com）：

- tag 必须以 `plugins-` 开头，例如 `plugins-2026.12.23`。
- 带 `-alpha` / `-beta` / `-rc` / `-pre` / `-dev` / `-draft` / `-test` 后缀的预发布会被客户端跳过。
- 每个 Release 必须上传：
  - `index.json`
  - 索引中列出的全部插件 JSON 文件（如 `douyin.json`）

切勿把插件 Release 发布到软件仓库 `dawn-zeta/MultiPublish`。

## index.json 格式

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-12-23T13:31:42.351Z",
  "plugins": [
    {
      "id": "douyin",
      "version": "2.0.0",
      "file": "douyin.json",
      "sha256": "<插件 JSON 文件原始 UTF-8 文本的 SHA-256 小写十六进制>",
      "engine": "^2.0.0",
      "notes": "内置平台 v2 基础清单"
    }
  ]
}
```

- `schemaVersion` 目前仅支持 `1`，顶层与插件项均不允许未知字段。
- `id` 与 `file`（大小写不敏感）在索引内唯一，`file` 必须是安全的 `.json` 文件名。
- `version` 必须与对应插件 JSON 内的 `version` 字段完全一致。
- `sha256` 按插件 JSON 文件原始 UTF-8 文本计算（`sha256sum douyin.json`）。
- 内置平台 id 对应的插件文件必须使用 v2 清单格式。
- `engine` 为内核版本范围，当前内核为 `2.0.0`，使用 `^2.0.0`。

## 发布插件更新流程

1. 修改对应插件 JSON，并同步提升文件内的 `version`（例如内置插件从 `2.0.0` 升到 `2.1.0`）。
2. 重新计算 `sha256`，更新 `index.json` 中的 `version`、`sha256`、`notes` 与 `generatedAt`。
3. 提交并推送本仓库。
4. 创建新的 `plugins-YYYY.MM.DD` Release，上传 `index.json` 与全部插件 JSON 文件作为 Release 资产。
