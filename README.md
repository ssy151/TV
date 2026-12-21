# 影视仓配置聚合仓库（TVBox Config Aggregator）

![配置状态](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fssy151%2FTV%2Fmain%2Foutput%2Fshield.json)
![更新频率](https://img.shields.io/badge/%E6%9B%B4%E6%96%B0-%E6%AF%8F%E5%A4%A9%202%20%E6%AC%A1-blue)

聚合 **21 个**公开影视仓 / TVBox 订阅：旧 10 源（肥猫、饭太硬、王二小、老刘备、小马、讴歌、4K小盒子、小盒子单仓、拾光多仓、挺好分享多仓）+ 新增 11 源（极恶论坛、fty、小撒、嗷呜、牛儿、CT影视、小湖伴、极恶论坛CNS、clun、CNB-jsm、王小二）。通过 **GitHub Actions 每天定时自动更新**，把结果直接提交回本仓库，供 **阅映、影视仓、TVBox、OK影视** 等软件拉取最新接口。

> 针对**阅映 App** 单独产出了 `output/yueying.json` 精选版（约 900 站、按订阅轮转、每个 csp_ 源绑定所属 jar），阅映里直接填这个地址即可；通用 TVBox 客户端用全量 `output/单仓聚合.json`。

> 所有配置均来自互联网公开分享，版权归原作者所有；本仓库仅做聚合与镜像，仅供学习交流，请勿商用。

---

## 一、源可用性状态

<!-- STATUS_START -->
> 🔄 最近更新：2026-12-22 05:54:52（北京时间） · 成功 **20/21** 个源
> 📦 聚合站点 **1683** 个（原始 2195，去重 494，csp_ 蜘蛛 1598，采集站 576，剔除本机代理 10、空壳 8）

| 配置源 | 状态 | 使用地址 |
| --- | --- | --- |
| 肥猫 | ✅ 成功 | `http://肥猫.net/tv` |
| 饭太硬 | ❌ 失败 | Expecting value: line 1 column 1 (char 0) |
| 王二小 | ✅ 成功 | `https://d.kstore.dev/download/9280/wex.json` |
| 老刘备 | ✅ 成功 | `https://raw.liucn.cc/box/m.json` |
| 小马 | ✅ 成功 | `https://szyyds.cn/tv/x.json` |
| 讴歌 | 📦 缓存 | 上次成功配置（本次未抓到，沿用缓存） |
| 4K小盒子 | ✅ 成功 | `http://xhztv.top/4k.json` |
| 小盒子单仓 | ✅ 成功 | `http://xhztv.top/xhz` |
| 拾光多仓 | ✅ 成功 | `http://xmbjm.fh4u.org/dc.txt` |
| 挺好分享多仓 | ✅ 成功 | `http://ztha.top/TVBox/GYCK.json` |
| 极恶论坛 | ✅ 成功 | `https://jijietvbox.lol/jieTVbox/jieluntan.json` |
| fty | ✅ 成功 | `https://jijietvbox.lol/tv/fty.json` |
| 小撒 | ✅ 成功 | `https://qist.wyfc.qzz.io/xiaosa/api.json` |
| 嗷呜 | ✅ 成功 | `https://jijietvbox.lol/tv/aowu.json` |
| 牛儿 | ✅ 成功 | `https://jijietvbox.lol/tv/niuer.json` |
| CT影视 | ✅ 成功 | `https://www.cttv.vip/ys/json/ctys.json` |
| 小湖伴 | ✅ 成功 | `https://jijietvbox.lol/tv/xiaohuban.json` |
| 极恶论坛CNS | ✅ 成功 | `https://jijietvbox.lol/jieluntan-cns.json` |
| clun | ✅ 成功 | `https://clun.top/box.json` |
| CNB-jsm | 📦 缓存 | 上次成功配置（本次未抓到，沿用缓存） |
| 王小二 | ✅ 成功 | `https://jijietvbox.lol/tv/wangxiaoer.json` |
<!-- STATUS_END -->

## 二、仓库结构

```
tvbox-ysc-config/
├── .github/workflows/update.yml   # GitHub Actions 自动更新工作流
├── config/sources.json            # 配置源列表（主地址 + 备用地址），可自行增删改
├── scripts/update.py              # 核心更新脚本（下载→校验→合并→落盘→更新状态）
├── output/                        # 更新产物（由脚本自动生成并提交）
│   ├── 多仓订阅.json               # 多仓聚合订阅（推荐，App 内可切换各源）
│   ├── 单仓聚合.json               # 单仓聚合（所有源 sites 合并成一个，开箱即用）
│   ├── shield.json                # shields.io 状态徽章数据
│   ├── status.json                # 各源更新状态（机器可读）
│   ├── feimao.json / fantaiying.json / ...  # 各源独立配置
│   └── ...
├── requirements.txt
└── README.md
```

> 输出 JSON 的通用元字段：
> - `updated_at`：本次生成时间（北京时间），每次 Actions 运行都会写入；
> - 单源文件（`<id>.json`）另有 `source`：`{id, name, url, cached}`，`cached=true` 表示本次抓取失败、沿用了上次缓存；
> - `status.json` 汇总各源抓取结果与合并统计。

### output 目录 26 个 JSON 一览（哪些能直接填进 TVBox）

| 类别 | 文件 | 数量 | 能不能直接填进 TVBox / 影视仓 |
| --- | --- | --- | --- |
| 单源存档 | `output/<id>.json`（feimao / 4k / clun / ctys / …；含多仓展开后的 shiguang / tinghao） | 20 | ✅ 单个源单独订阅，等价于该订阅原始配置（已做 TVBox 兼容清理；多仓源已展开成单仓） |
| 单仓聚合 | `output/单仓聚合.json` | 1 | ✅ 全量合并，TVBox / 影视仓直接填 |
| 多仓订阅 | `output/多仓订阅.json` | 1 | ✅ 支持多仓的壳（影视仓 / TVBox 多仓版）填这个，内部 21 个子订阅 |
| 精选版 | `output/yueying.json`、`output/阅映聚合.json`（内容相同） | 2 | ✅ 阅映 / TVBox / 影视仓均可直接填 |
| 状态元数据 | `output/status.json`、`output/shield.json` | 2 | ❌ 不是订阅配置（各源抓取状态 / shields 徽章数据），壳不识别，属正常 |

> 注：`饭太硬` 源目前抓取失败且没有缓存，所以单源文件是 20 个（共 26 个 JSON）；它抓取成功后会自动多出 `fantaiying.json`（变为 27 个）。`shiguang.json` / `tinghao.json` 是「多仓」源，Actions 运行时会自动抓取子线路合并成标准单仓（日志里可见 `[MULTI]` / `[SUB-OK]`），合并成功后这两个文件和其他单源一样可直接填进单仓版 TVBox。

> 所有能当配置用的 JSON（20 单源 + 单仓聚合 + 多仓订阅 + yueying + 阅映聚合 = 24 个）统一经过同一套 TVBox 兼容清理：URL 去零宽字符、`ext` 转字符串、数值字段转 int、`searchable/quickSearch/filterable` 补默认值、`key` 去重；生成脚本每次运行都会重写全部 26 个文件（带 `updated_at`），都会出现在自动更新提交里。

## 三、在阅映 / 影视仓 / TVBox 中使用

### 3.1 阅映 App（推荐填这个）

阅映单订阅有导入条数上限（旧版本是 400；脚本里的 `YUEYING_CAP` 已按新版上限设为 3000），且只支持 `maccms / maccmsweb / tvbox_jar` 三类适配器，所以用专门的**精选版**：

- **主地址（jsDelivr CDN，国内较稳）**：
  `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/yueying.json`
- 备用地址（GitHub 原始文件，内容最新，国内可能慢）：
  `https://raw.githubusercontent.com/ssy151/TV/main/output/yueying.json`
- 备用地址（gh-proxy 加速）：
  `https://gh-proxy.org/https://raw.githubusercontent.com/ssy151/TV/main/output/yueying.json`

精选版做了这些适配，**不需要改阅映一行代码**：

1. 总数控制在 `YUEYING_CAP` 以内（当前 3000；若你的阅映版本仍是 400 上限，把 `scripts/update.py` 里的 `YUEYING_CAP` 改成 380 再跑一次即可）；
2. 只保留阅映能播的影视点播源，剔除网盘 / 音乐 / 直播 / 电台 / 配置 / 豆瓣等非视频源，以及 py/node/type4 等不支持的形态与无 jar 的 csp 源；JS 规则源（drpy，`api` 指向 `.js`）按规则可下载率优先保留；
3. 每个 `csp_` 源都注入了**它所属订阅的 jar 绝对地址**（不同订阅的 jar 不一样，旧版共用一个顶层 jar 会导致大量源失效），相对路径的 jar / ext 也已补成绝对 URL；
4. 采集站（maccms）优先，并按订阅来源**轮转**挑选，避免名额被某一个订阅占满；
5. 修正了「刺桐」系列采集站把真实接口放在 `api`、却把解析壳地址放在 `url` 导致阅映按 `url` 去重误删的问题（精选时自动去掉壳 `url`）。

> 阅映里操作：**源管理 → 订阅 → 新增订阅**，粘贴上面的主地址，保存后点一次「刷新」即可。订阅会随 Actions 每天自动更新；若 jsDelivr 缓存了旧文件，可在订阅里手动刷新，或改用 raw 地址。

### 3.2 通用 TVBox / 影视仓（用全量版）

| 类型 | 地址 | 说明 |
| --- | --- | --- |
| **全量单仓聚合** | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/单仓聚合.json` | 所有成功源合并去重，约 1000+ 站，TVBox 直接填 |
| 全量单仓（raw 备用） | `https://raw.githubusercontent.com/ssy151/TV/main/output/单仓聚合.json` | 同上，GitHub 原始地址 |
| **多仓订阅** | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/多仓订阅.json` | App 内可在各子订阅之间切换，精选版排在最前 |
| **精选版（TVBox 兼容）** | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/yueying.json` | 已做 key 去重 / ext 字符串化 / 去不可见字符，TVBox、影视仓、阅映 均可直接填 |

> ⚠️ **阅映不要直接填全量版**：全量版有 1000+ 站，超过旧版 400 的导入上限（且排在前面的旧源会占满名额）。阅映请用 3.1 的 `yueying.json`；若你的阅映版本已支持 3000 条，全量版也可以用。

### 3.3 单独使用某个源

| 单仓 | 地址（jsDelivr） |
| --- | --- |
| 肥猫 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/feimao.json` |
| 饭太硬 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/fantaiying.json`（源抓取失败时该文件不产出，链接会 404） |
| 王二小 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/wangerxiao.json` |
| 老刘备 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/laoliubei.json` |
| 小马 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/xiaoma.json` |
| 讴歌 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/ouge.json` |
| 4K小盒子 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/4k.json` |
| 小盒子单仓 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/xiaohezi.json` |
| 拾光多仓 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/shiguang.json` |
| 挺好分享多仓 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/tinghao.json` |
| 极恶论坛 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/jieluntan.json` |
| fty | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/fty.json` |
| 小撒 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/xiaosa.json` |
| 嗷呜 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/aowu.json` |
| 牛儿 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/niuer.json` |
| CT影视 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/ctys.json` |
| 小湖伴 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/xiaohuban.json` |
| 极恶论坛CNS | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/jieluntan_cns.json` |
| clun | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/clun.json` |
| CNB-jsm | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/cnb_jsm.json` |
| 王小二 | `https://cdn.jsdelivr.net/gh/ssy151/TV@main/output/wangxiaoer.json` |

> 多仓订阅与单仓文件里的地址由脚本根据 `GITHUB_REPOSITORY` 环境变量自动生成（默认 jsDelivr 前缀）。若 jsDelivr 缓存旧内容，可改用 raw.githubusercontent.com 或 `gh-proxy.org` 加速前缀。

### 3.4 在 TVBox / 影视仓 里直接使用 `yueying.json`（已做兼容清理）

`output/yueying.json` 既给阅映用，也能直接填进 TVBox / 影视仓：

- 生成时会做 **TVBox 兼容清理**：`api / jar / spider` 去掉零宽字符（上游 spider 末尾带 U+200E 会让 md5 校验失败）、`ext` 统一转成 JSON 字符串（TVBox 用 Gson 按 String 解析，遇到对象会整份配置加载失败）、`type / searchable / quickSearch / filterable / playerType` 统一为整数、补齐 `searchable / quickSearch / filterable` 默认值、**`key` 去重**（TVBox 以 key 作为站点唯一标识，重名会被覆盖）、去掉「类型」等非标准字段。
- 全部站点已绑定各自订阅的 jar（`jar` / `spider` 都写），不会出现「所有 csp_ 共用第一个订阅 jar」的问题。
- 仍有约 80 个 drpy JS 规则源（`api` 指向 `.js`、没有 jar），Java 版 TVBox 不支持 JS 引擎，这些站点在 TVBox 里会加载失败，但不影响其它站点；阅映 / 支持 JS 的壳不受影响。

## 四、自动更新机制

- 推送后，GitHub 自动识别 `.github/workflows/update.yml`。
- 默认每天 **02:00 和 14:00（UTC，即北京时间 10:00 和 22:00）** 自动更新一次。
- 也可在 **Actions → Auto Update TVBox Configs → Run workflow** 手动触发。
- 更新结果自动提交回 `main` 分支，README 状态表与徽章同步刷新。
- **每次运行都会刷新全部输出文件的 `updated_at` 字段**（单源文件还带 `source: {id, name, url, cached}`，失败源沿用缓存时 `cached=true`），所以 `output/` 下 26 个 JSON（21 个单源 + 单仓聚合 / 多仓订阅 / yueying / 阅映聚合 / status / shield）每次都会出现在自动更新提交里，不会再出现「只有 9 个 JSON 更新、其余 17 个一直停在手工上传时间」的情况。
- 徽章 `shield.json` 的 message 带 `MM-DD HH:MM` 更新时间，每次运行都会变化。
- 工作流使用内置 `GITHUB_TOKEN`，无需配置任何密钥。

## 五、自定义配置源

编辑 `config/sources.json` 即可增删配置源或更换地址：

```json
{
  "id": "mysource",
  "name": "我的源",
  "urls": [
    "https://example.com/tv",
    "https://backup.example.com/tv"
  ]
}
```

- `id`：输出文件名（建议英文小写）。
- `name`：在多仓订阅与状态表中展示的名字。
- `urls`：依次尝试的地址列表，第一个成功的会被使用；可按"主地址在前、备用在后"排列。
- 修改后推送到 `main` 分支即会自动触发一次更新。

## 六、本地手动更新（可选）

```bash
pip install -r requirements.txt
REPO=ssy151/TV python scripts/update.py
```

## 七、脚本特性

- **中文域名自动转 punycode**：`饭太硬.com` → `xn--sss604efuw.com`，避免 DNS 解析失败。
- **多地址回退**：每个源按顺序尝试主/备用地址，单个地址失败不影响其他源。
- **智能重试**：仅对超时、连接错误、空响应等瞬态问题退避重试；4xx/5xx 等确定性失败直接跳过。
- **兼容多仓订阅**：既支持单仓（含 sites 字段），也支持多仓订阅（顶层 urls 数组）格式。
- **多仓源自动展开**：顶层是 `urls` 的多仓订阅（拾光多仓、挺好分享多仓）会自动顺序抓取前 15 条子线路，合并成带 `sites` 的标准单仓再存档，因此 `output/shiguang.json`、`output/tinghao.json` 可以直接填进单仓版 TVBox / 影视仓；子线路全部失败时才保留原始多仓格式（日志里有 `[MULTI]` / `[SUB-OK]` / `[SUB-FAIL]`）。
- **反爬兼容**：使用简洁 UA（部分接口对完整浏览器 UA 下发挑战页），自动剔除 JSON 内嵌的 `//` 注释，兼容未转义控制字符。
- **聚合单仓**：把所有成功源的 `sites` 按「普通站 api 归一化 / csp 站 类名+key+ext 指纹+jar」去重合并（同名 `csp_XBPQ` 但 ext 选择器不同的站不会被误删），`lives/parses` 等列表合并去重；自动剔除 `127.0.0.1` 等本机代理地址与空壳站。
- **多 jar 绑定**：每个 csp_ 站优先用站点自带 `spider/jar/plugin`，否则注入其所属订阅的顶层 spider 绝对地址，避免多订阅共用一个 jar 导致源失效；相对路径的 jar、ext 自动补全为绝对 URL（保留 `;md5;` 校验段）。
- **阅映精选版**：`output/yueying.json` 专门适配阅映的导入上限（`YUEYING_CAP`，当前 3000）与三类适配器，剔除网盘/音乐/直播等非视频源与不支持的脚本形态，采集站与 JS 规则源优先、csp 源按订阅轮转，并修正解析壳 `url` 导致的误去重。
- **状态可视化**：每次更新自动刷新 README 状态表与 shields.io 徽章。
- **部分成功可用**：只要有一个源成功就产出可用订阅，失败源自动沿用上次缓存，记录在 `status.json` 与 README 状态表。

## 八、常见问题

- **某个源一直失败？** 大部分源做了地区/频率限制，GitHub Actions 与本地网络环境不同，可能某个环境能访问、另一个不能。脚本会按 `urls` 顺序自动尝试所有备用地址，只把成功的写入。例如「饭太硬」的 `.xyz` 域名已无法解析，配置里已改为依次尝试 `.com` / `.net` / `.cc`；三个都失败时该源沿用缓存，没有缓存则不产出 `fantaiying.json`。
- **自动提交会不会死循环？** 不会。push 触发只监听 `config/`、`scripts/`、`requirements.txt` 的变更，自动提交只改 `output/` 与 README 状态区，不会再次触发。

## 九、免责声明

本项目仅用于学习、测试与个人使用；聚合的接口资源来自互联网公开分享，版权归原作者所有。若涉及侵权，请联系删除相应内容。

## 十、来源说明

本项目基于 [oiybu/tvbox-ysc-config](https://github.com/oiybu/tvbox-ysc-config) 修改，主要改动：

- 仓库地址、徽章与全部订阅链接改为本仓库 `ssy151/TV`，`scripts/update.py` 的 `DEFAULT_REPO` 同步修改，本地运行不会再生成上游地址；
- 删除上游带过来的本机调试残留（`probe_self.py`、`run_self.log`），并在 `.gitignore` 中屏蔽日志与调试脚本；
- 修正文档与脚本/产物不一致之处（源数量、阅映导入上限 `YUEYING_CAP`、JS 规则源说明），并标注「饭太硬」失败时单仓文件不产出；
- 「饭太硬」域名候选改为 `.com` / `.net` / `.cc`，去掉已无法解析的 `.xyz`。
