# 免费大模型日报 · 2026-12-24

> 13:10 快照 · 官方接口与官方页面 · 免费池日内会波动

## 今日值得看

- **腾讯 Hy4.1 Flash 正式发布并开源**：较 Hy4 Flash 速度提升 25%、总 Token 消耗减少 30% 以上；OSWorld 2.1 达 74.9%（+6.8 个百分点）。API 输入 ¥0.5、输出 ¥2、缓存命中 ¥0.02/百万 Token 不变；WorkBuddy 限免至 2027/1/31。已上线 TokenHub、OpenRouter、OpenCode、Hermes Agent 等，三池新增均为付费档。
- **Command Code 免费席更正**：官方定价页现标 Crux Alpha 免费至 **2027-01-05 00:00 UTC**，更正上期“12/22 已止”的结论。当前免费模型为 Crux Alpha、Glyph Cluster、Flint 1.1、Beam 1.0 Contributor 共 4 款；Provider API 从 GOAT 档起支持，Go 仅客户端。
- **临期**：Inception Mercury API **12/28 彻底关停**，每 Key 1 亿免费 Token 须提前用完并导出日志/账单；12/31 七牛 Conatus、TokenHub、SCNet、Zen 折扣集中收官。

## 实时接口清点（vs 12/23）

| 通道 | 总量变化 | 免费席 |
|---|---|---|
| OpenRouter | 488 → 490 | 零价 18 / `:free` 14，均持平 |
| OpenCode Zen | 146 → 145 | 免费 11 → 10 |
| Nous Portal | 430 → 432 | `:free` 1，持平 |
| Kilo Gateway | 478 → 480 | `isFree` 15，持平 |

- OR 新增 `scaledown/toolcall-fast`、`tencent/hy4.1-flash`，均付费、无删除。Toolcall-Fast 为 $0.04 输入、输出免费，不是零价；免费档 50 次/日，累计充值 $10 后 1000 次/日。
- Zen 撤 `subq-savant-1.4-free`；现役 10 款：Big Pickle、DeepSeek V4.1 Flash、Flint 1.1、Hy4 Flash、Iceman、Jev 1.13、MiMo V2.6 Flash、Muse Ember 1.1、Nemotron 3.5 Lightning / Super VL。免费模型仅 OpenCode 客户端内用。
- Nous 新增 `elorian/glimpse`、`scaledown/toolcall-fast`、`tencent/hy4.1-flash`；撤付费 `subquadratic/subq-savant-1.5`。免费仍仅 `upstage/solar-mini-4-5:free`。
- Kilo 新增两款与 OR 同步、均非免费；匿名 200 次/小时/IP，免费集合含 INTELLECT-4、Nemotron 系、Beam Contributor、Glyph Cluster。

## 量大能用

- 七牛 Conatus：实名每日 **1 亿 Token**（充值后最高 10 亿/日），1M 上下文 / 128K 输出、工具调用与缓存，12/31 23:59 止，当日清零、不自动转付费。
- 腾讯云 TokenHub：语言模型与多模态理解模型各 **100 万 Token**，领取后 1 年有效，领取截止 12/31。
- Google AI Studio：Gemini Helium、4 Hydrogen、3.8 / 3.6 Flash 有免费档；4 Carbon / Neon 无免费档。免费档数据可能用于改进产品。
- 国内常驻：智谱 GLM-4.7-Flash / GLM-4.6V-Flash 长期免费；硅基流动 9B 及以下开源模型永久免费 + 实名 16 元券。

## 价格与口径

- OR 本期 15 笔调价：`tencent/hy4-flash` 输入 $0.07→$0.035、输出 $0.281→$0.1405；`deepseek-v4.1-flash-1214` 输入 $0.034→$0.020、输出 $0.46→$0.10；`thinkingmachines/inkling-2-mini` 双降约 59%。反向 `~moonshotai/kimi-pro-latest` / `moonshotai/kimi-k3.1-pro` 输入 $0.2298→$0.30，输出 $8.991→$8。
- freellm.net **522+ / 31 家 / 245 verified**（12/23，Gemini Helium 94 榜首）；llmperks 12/24 新增 UnoRouter 两款 Qwen SEA-LION V5 免费端点，但缺官方额度与规格细节，仅列观察项。
- 价格单位美元/百万 token；第三方聚合站普遍滞后，额度一律回官方接口与控制台核。
