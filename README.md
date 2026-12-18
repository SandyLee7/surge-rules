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

## 在 Surge 中配置

本仓库文件可直接以「外部规则集（External Rule-Set）」方式引用。raw 地址：

```
https://raw.githubusercontent.com/SandyLee7/surge-rules/main/Dia-Surge.list
https://raw.githubusercontent.com/SandyLee7/surge-rules/main/Taobao.list
https://raw.githubusercontent.com/SandyLee7/surge-rules/main/FitnessPlus.list
https://raw.githubusercontent.com/SandyLee7/surge-rules/main/AppleTV.list
```

### 方式一 · 改配置文件（`[Rule-set]` 定义 + `[Rule]` 引用）

分两步：在 `[Rule-set]` 段声明规则集（起个短名，`behavior` 决定索引方式），再在 `[Rule]` 段用 `RULE-SET,短名,策略组` 引用。把策略组名换成你自己的分组。

```ini
[Rule-set]
Dia = https://raw.githubusercontent.com/SandyLee7/surge-rules/main/Dia-Surge.list,behavior=domain
Taobao = https://raw.githubusercontent.com/SandyLee7/surge-rules/main/Taobao.list,behavior=classic
FitnessPlus = https://raw.githubusercontent.com/SandyLee7/surge-rules/main/FitnessPlus.list,behavior=domain
AppleTV = https://raw.githubusercontent.com/SandyLee7/surge-rules/main/AppleTV.list,behavior=domain

[Rule]
; 下面这几行要放在 GEOIP,CN / apple.com / FINAL 等宽泛规则之前，否则会被提前吸走
RULE-SET,Dia,你的Dia策略组
RULE-SET,Taobao,直连
RULE-SET,FitnessPlus,你的美区策略组
RULE-SET,AppleTV,你的美区策略组
```

**关于 `behavior`：**
- 纯域名规则集（Dia / Fitness+ / Apple TV，只含 `DOMAIN*`）用 `behavior=domain`，命中更快、可被索引。
- **Taobao 必须用 `behavior=classic`**——它混有 `IP-CIDR` / `IP-ASN` 等非域名规则，`domain` 行为不认。拿不准时统一用 `classic` 最保险（`classic` 支持任意规则类型，也允许文件里的 `#` 注释）。

改完 `保存` 即可，Surge 会自动下载外链规则集。

### 方式二 · 用 surge-cli 管理（配合内置 Surge 控制）

不想手动编辑整个配置文件时，按 section 增量修改更安全——`profile section set` 会在写入前校验整份配置、写完后自动 reload，并用 `revision` 防止并发覆盖（需 Surge Controller 协议 ≥ 31，较老版本请走方式一或图形界面）。

```bash
# 1. 列出各 section 及所在文件、revision
surge-cli profile section list

# 2. 取出 [Rule-set]，加上面四行定义后写回（<rev> 换成 list 里的 revision）
surge-cli profile section get Rule-set > rs.txt
#   编辑 rs.txt 增加 [Rule-set] 的四行
surge-cli profile section set Rule-set rs.txt <rev>

# 3. 取出 [Rule]，把 RULE-SET 引用插到宽泛规则之前，再写回
surge-cli profile section get Rule > rule.txt
#   编辑 rule.txt
surge-cli profile section set Rule rule.txt <rev>

# 4. 若规则集内容有更新，强制重新拉取外部资源
surge-cli external-resource update all
```

**验证是否生效（无需下载文件去 grep）：**

```bash
# 这个域名会命中哪条规则、最终走哪个策略
surge-cli rule match clients4.google.com
surge-cli rule explain https://amp-api.fitness.apple.com   # 还会逐跳展示策略组解析原因

# 只想临时试一条路由，立即生效、退出即失效、不改配置
surge-cli rule temp add "DOMAIN-SUFFIX,formula1.com,你的美区组"
surge-cli rule temp flush
```

`rule match/explain` 会返回 `matched-sub-rules`，直接告诉你是哪个 rule-set 里的哪一条命中，用来排查「为什么没走对」最方便。

## 使用要点

- **顺序敏感**：`RULE-SET` 引用行要放在宽泛规则（如 `apple.com`、`GEOIP,CN`、`FINAL`）之前，否则会被提前匹配走掉。
- **出口一致性**：阿里系、Apple 订阅类的成败很大程度取决于「同一业务的所有域名走同一稳定出口」，不要把相关域名拆到不同策略组。
- **地区限制**：Dia、Apple TV+、Fitness+ 都依赖特定地区出口（多为美区），请确认所朝节点真的在目标地区。

## 免责声明

这些规则均为个人实测整理，不保证对所有人、所有环境、所有时间点都有效。GitHub 上部分域名规则会随服务端变化而过期，请按需自查、随时更新。
