# Rules

Surge 分流规则集（.list），在 Surge 配置的 [Rule] 里通过 RULE-SET 引用 raw 链接。规则行不带策略，走向由 RULE-SET 行末指定的策略决定。

| 规则集 | 覆盖 | raw 链接 |
|---|---|---|
| Meta 四件套 | Instagram、Facebook、Threads、Muse（Meta AI） | https://raw.githubusercontent.com/yxfxxoo/Rules/main/MetaApps.list |
| Grok 与 Twitter | Twitter（X）、Grok、SpaceXSI、Cursor | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Grok_Twitter.list |
| Claude | Claude、Anthropic、MCP | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Claude.list |
| F1 TV 与 Formula1 | F1 TV、Formula1 官网与官方家族 | https://raw.githubusercontent.com/yxfxxoo/Rules/main/F1TV.list |

引用示例：

```
RULE-SET,https://raw.githubusercontent.com/yxfxxoo/Rules/main/MetaApps.list,Meta
```

## 图标集（Surge）

图标来源：[jennieveloramae/Icons](https://github.com/jennieveloramae/Icons)（MIT License），145 个 144×144 透明 PNG，已按分类存放在本仓库 `icons/` 下。

**图标集订阅（在 Surge 的图标集设置里粘贴这一条）：**

https://raw.githubusercontent.com/yxfxxoo/Rules/main/surge-icons.json

**单个图标 raw（按分类）：**

- 应用（95 个）：`https://raw.githubusercontent.com/yxfxxoo/Rules/main/icons/apps/<名称>.png`，如 `.../icons/apps/Netflix.png`
- 分组（21 个）：`https://raw.githubusercontent.com/yxfxxoo/Rules/main/icons/groups/<名称>.png`，如 `.../icons/groups/Streaming.png`
- 地区（29 个）：`https://raw.githubusercontent.com/yxfxxoo/Rules/main/icons/flags/<代码>.png`，如 `.../icons/flags/US.png`

也可以用不带分支名的 jsDelivr 形式：把 `raw.githubusercontent.com/yxfxxoo/Rules/main/` 换成 `cdn.jsdelivr.net/gh/yxfxxoo/Rules/` 即可（有缓存，更新不实时）。
