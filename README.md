# 自定义 Clash 规则

保留 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 原有白名单规则的顺序、策略组以及对 `release` 分支的引用。没有把上游规则复制成静态快照，因此转换器重新生成订阅时会读取更新后的规则（可能受转换器和 GitHub 缓存影响），不用手动同步仓库。

## 加一条自己的直连规则

1. 在 GitHub 打开 [`custom/direct.list`](custom/direct.list)，点铅笔编辑。
2. 每行添加一条，例如 `DOMAIN-SUFFIX,example.com`（整个域名及其所有子域名直连），或者 `DOMAIN,example.com`（只匹配这个域名）。不用写 `,DIRECT`。
3. 提交到 `main`，回到 Clash / Mihomo 更新**订阅**并选择**规则（Rule）**模式。不用重新部署 Cloudflare。编辑的是规则，不用重新添加订阅地址。

第一条自定义规则是 `DOMAIN-SUFFIX,bjut.edu.cn`。自定义直连列表排在上游规则前面，使用内置的 `DIRECT`，不受上游代理策略组选择影响。需要其他策略时，可以在 [`subconfig.ini`](subconfig.ini) 的自定义区加内嵌规则，例如 `ruleset=🚀 节点选择,[]DOMAIN-SUFFIX,example.com`；先匹配的规则优先。

外部配置地址（用于 Subconverter 的 `config`）：

```text
https://raw.githubusercontent.com/3160696/clash-rules-personal/main/subconfig.ini
```

仓库是公开的，只放规则；不要提交节点、订阅地址或密钥。
