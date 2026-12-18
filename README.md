# surge-rules

个人整理的 Surge 分流规则集，主要覆盖 **AI 浏览器 / 阿里系防风控 / Apple 订阅流媒体** 三类常见「直连还是走代理、走哪个区」踩坑场景。格式为 Surge `RULE-SET`（`.list`），同样适用于 Shadowrocket / Loon / Stash 等兼容客户端。

> 每份文件头部都带有详细的注释和实测说明，本 README 只做索引和速查。用之前请先读对应文件里的注释。

## 规则清单

| 文件 | 适用场景 | 关键提示 |
|---|---|---|
| [`Dia-Surge.list`](Dia-Surge.list) | Dia Browser 账号登录 / 同步 / 特性开关 | 策略出口必须在 **美国 / 新加坡 / 台湾 / 日本**；**香港节点不受支持**，会报 `restrictedCountry`，表现为登录转圈、重启后要求重登 |
| [`Taobao.list`](Taobao.list) | 淘宝 / 天猫 / 闲鱼 / 支付宝 防风控、防滑块 | 核心是把阿里妈妈、埋点、HTTPDNS 等风控探针域名固定走同一出口，避免分流不均触发滑块 |
| [`FitnessPlus.list`](FitnessPlus.list) | Apple Fitness+ | 需放在 `apple.com` / `GEOIP,CN` 等宽泛规则**之前**；建议单独建 select 组固定一条**美区低延迟节点**（4K 流对丢包敏感） |
| [`AppleTV.list`](AppleTV.list) | Apple TV+ 美区体育 + F1 TV | 覆盖 Apple TV+ 地区检测、原生流媒体端点及 F1 TV 独立端兜底 |

## 用法

**方式一 · 外链规则集（推荐）**

在 Surge 配置 `[Rule]` 段引用，策略名换成你自己的策略组：

```ini
[Rule]
RULE-SET,<本仓库 raw 地址,Dia>
RULE-SET,<本仓库 raw 地址,Taobao>
RULE-SET,<本仓库 raw 地址,FitnessPlus>
RULE-SET,<本仓库 raw 地址,AppleTV>
```

raw 地址形如：

```
https://raw.githubusercontent.com/SandyLee7/surge-rules/main/<文件名>
```

**方式二 · 直写**

把 `.list` 里每条 `DOMAIN*` 行末尾补一个 `,策略名` 后，直接贴进 `[Rule]` 段。

## 使用要点

- **顺序敏感**：这些规则要放在宽泛规则（如 `apple.com`、`GEOIP,CN`、`FINAL`）之前，否则会被提前匹配走掉。
- **出口一致性**：阿里系、Apple 订阅类规则的成败很大程度取决于「同一业务的所有域名走同一稳定出口」，不要把相关域名拆到不同策略组。
- **地区限制**：Dia、Apple TV+、Fitness+ 都依赖特定地区出口（多为美区），请确认所朝节点真的在目标地区。

## 免责声明

这些规则均为个人实测整理，不保证对所有人、所有环境、所有时间点都有效。GitHub 上部分域名规则会随服务端变化而过期，请按需自查、随时更新。
