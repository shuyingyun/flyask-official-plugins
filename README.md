# flyask-official-plugins

平台官方插件市场（`marketplace.json` + 插件目录）。插件内容由平台安装器从本仓库**拉取**，
主代码仓库不存插件包。

## 结构

```
marketplace.json      # 市场清单：每个插件的名字、版本、许可证、在仓库里的路径
<plugin-name>/        # 一个插件一个目录
  .zcode-plugin/plugin.json
  skills/ ...
```

## 插件清单

| 插件 | 版本 | 许可证 | 来源 |
| --- | --- | --- | --- |
| design | 0.8.0 | Apache-2.0 | ZCode 官方市场（Z.ai） |
| visualize | 0.1.2 | Apache-2.0 | ZCode 官方市场（Z.ai） |
| documents | 0.2.10 | Apache-2.0 | ZCode 官方市场（Z.ai） |

Third-party plugins retain their original licenses — see `<plugin>/LICENSE*` inside each package.

## 新增 / 升级插件

1. 新建或修改 `<plugin-name>/`（必须含 `.zcode-plugin/plugin.json`；升级就原地改内容 + 版本号）。
2. 在 `marketplace.json` 的 `plugins` 数组里加/改一条：

   ```json
   {
     "name": "<plugin-name>",
     "version": "x.y.z",
     "description": "…",
     "category": "content",
     "source": {
       "source": "github",
       "repo": "shuyingyun/flyask-official-plugins",
       "ref": "main",
       "path": "<plugin-name>"
     }
   }
   ```

3. 提 PR。评审两件事：许可证干净（Apache-2.0 / MIT 等宽松许可）、目录里 manifest 合法。
   只接受内容型 / 非宿主锚定的包；引用 ZCode 宿主专有工具（如 `mcp__node_repl__js`）的包不收。

## 平台侧配置

```
PLUGIN_OFFICIAL_MARKETPLACE_URL=https://raw.githubusercontent.com/shuyingyun/flyask-official-plugins/main/marketplace.json
```

平台商店页拉这份清单；安装时按条目里的 `path` 从本仓库取对应子目录的包。