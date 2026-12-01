# 自定义 Clash 规则

保留 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 原有白名单顺序和策略组。Clash / Mihomo 从上游 `release` 分支直接下载规则集，每天检查更新，仓库不复制上游快照。自定义直连规则优先于所有上游规则。

## 加一条自己的直连规则

1. 在 GitHub 打开 [`custom/direct.yml`](custom/direct.yml)，点铅笔编辑。
2. 照现有格式添加一行，例如 `  - DOMAIN-SUFFIX,example.com`（域名和所有子域名直连），或 `  - DOMAIN,example.com`（只匹配该域名）。不用再写 `,DIRECT`。
3. 提交到 `main`。回到 Clash / Mihomo 更新**订阅**并使用**规则（Rule）**模式。如果规则集已缓存，可以手动更新 `personal-direct`，也可以等待它下一次检查。改规则不用改订阅地址、不用重新部署 Cloudflare。

当前直连规则见 [`custom/direct.yml`](custom/direct.yml)。这些规则使用内置的 `DIRECT`，不受其他代理策略组选择影响。

- [`clash-base.yml`](clash-base.yml)：Clash / Mihomo 的规则集顺序及路由；可在 `rules:` 开头添加其他优先规则，例如 `  - DOMAIN-SUFFIX,example.com,🚀 节点选择`。
- [`rules.ini`](rules.ini)：Subconverter 外部配置入口。Clash / Mihomo 使用在线规则集而不是把数万条规则直接写进订阅；其他支持的转换格式走规则生成器，仍引用同一份自定义和上游规则。

外部配置地址：

```text
https://raw.githubusercontent.com/3160696/clash-rules-personal/main/rules.ini
```

仓库公开，只放规则；不要提交节点、订阅地址或密钥。
