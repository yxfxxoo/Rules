# Rules

Surge 分流规则模块（.sgmodule），在 Surge 中通过 raw 链接引用。

| 模块 | raw 链接 |
|---|---|
| Ai（Grok、Manus） | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Ai.sgmodule |
| Meta（Instagram、Threads、Facebook、Muse） | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Meta.sgmodule |
| 流媒体（F1 TV、緯來、SBS、France TV、ITVX、RTVE、RaiPlay、iHeart、NBC） | https://raw.githubusercontent.com/yxfxxoo/Rules/main/F1_TV.sgmodule |

规则里引用的策略组名（US、NL、TW、AU、FR、UK、ES、IT、Twitter 等）需与 Surge 当前配置中的策略组对应。

## .list 版本（RULE-SET 引用）

| 规则集 | raw 链接 |
|---|---|
| Ai | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Ai.list |
| Grok 与 Twitter | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Grok_Twitter.list |
| F1 TV 与 Formula1 | https://raw.githubusercontent.com/yxfxxoo/Rules/main/F1TV.list |
| Meta | https://raw.githubusercontent.com/yxfxxoo/Rules/main/Meta.list |
| Meta 四件套（Instagram、Facebook、Threads、Muse） | https://raw.githubusercontent.com/yxfxxoo/Rules/main/MetaApps.list |
| 流媒体 | https://raw.githubusercontent.com/yxfxxoo/Rules/main/F1_TV.list |

在 Surge 配置的 [Rule] 里引用，例如：

```
RULE-SET,https://raw.githubusercontent.com/yxfxxoo/Rules/main/F1_TV.list,US
```

规则行不带策略，统一由 RULE-SET 行末指定的策略决定走向。

## 图标集（Surge）

图标来源：[jennieveloramae/Icons](https://github.com/jennieveloramae/Icons)（MIT License），144 个 144×144 透明 PNG，已按分类存放在本仓库 `icons/` 下。

**图标集订阅（在 Surge 的图标集设置里粘贴这一条）：**

https://raw.githubusercontent.com/yxfxxoo/Rules/main/surge-icons.json

**单个图标 raw（按分类）：**

- 应用（94 个）：`https://raw.githubusercontent.com/yxfxxoo/Rules/main/icons/apps/<名称>.png`，如 `.../icons/apps/Netflix.png`
- 分组（21 个）：`https://raw.githubusercontent.com/yxfxxoo/Rules/main/icons/groups/<名称>.png`，如 `.../icons/groups/Streaming.png`
- 地区（29 个）：`https://raw.githubusercontent.com/yxfxxoo/Rules/main/icons/flags/<代码>.png`，如 `.../icons/flags/US.png`

也可以用不带分支名的 jsDelivr 形式：把 `raw.githubusercontent.com/yxfxxoo/Rules/main/` 换成 `cdn.jsdelivr.net/gh/yxfxxoo/Rules/` 即可（有缓存，更新不实时）。
