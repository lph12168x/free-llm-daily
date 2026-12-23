# 免费大模型日报 · 2026-12-23

> 13:10 快照 · 官方接口与官方页面 · 免费池日内会波动

## 今日值得看

- **四家新免费源**：Inferaft 每日 **500 万 Token** 跑 `deepseek-v4.1-flash`（00:00 UTC 重置、任意 5h ≤200 万、2 并发，至 2027/3/30，免绑卡）；cheapllm.shop 的 `qwen4-35b-a3b` 免费、1M/图文、4 并发、无每小时上限（DeepSeek 两款已转纯付费）；Plugsky 免费档 2 款、新号每日 100 次 / 5 万 Token；Hanzo AI 目录标 free 但额度口径冲突，以控制台到账为准。中转池禁发敏感代码、密钥与隐私数据。
- **临期提醒**：Inception Mercury API **12/28 彻底关停**，每新 Key 1 亿免费 Token（Mercury 3，1M）须在关停前用完；12/24 智谱 GLM-5.3-Flash 套餐消耗减半、OR FLUX 3.1 Video 五折止；12/31 七牛 Conatus、腾讯云 TokenHub、超算 SCNet、Zen Gemini Flash/Jev 1.16 五折集中收官；OR 免费集合页标 `z-ai/glm-5.3:free` 将于 **2027/1/7** 下架。

## 实时接口清点（vs 12/22）

| 通道 | 总量变化 | 免费席 |
|---|---|---|
| OpenRouter | 488 → 488 | 零价 18 / `:free` 14，一进一出 |
| OpenCode Zen | 146 → 146 | 免费 11，持平 |
| Nous Portal | 429 → 430 | `:free` 1，持平 |
| Kilo Gateway | 478 → 478 | `isFree` 15，一进一出 |

- OR / Kilo 同步：`scaledown/toolcall-fast:free` 退出、`particle-ai/particle-1:free` 回归；OR 另新增 Claude Opus/Sonnet 5.6 与 Gemini Nano Banana 3 的 `:batch` 付费档，撤 ling-3.0-flash / hermes-4-405b / nemotron-3-nano-30b-a3b。OR 免费档 50 次/日，累计充值 $10 后 1000 次/日。
- OR 7 日用量前列免费强模：Nemotron 3 Ultra（4.88T）、3.5 Super VL（3.2T）、Decider V1.3（1.1T）、3.5 Lightning、INTELLECT-4、GLM 5.3、Flint 1.1、Particle-1。
- Zen 免费 11 款含 DeepSeek V4.1 Flash、Hy4 Flash、MiMo V2.6 Flash、Nemotron Lightning/Super VL、Flint 1.1、Muse Ember 1.1、SubQ Savant 1.4、Big Pickle、Iceman、Jev 1.13；Ember 1.1 / Savant 1.4 官方免费窗已过但入口仍在，优先消耗；免费模型仅 OpenCode 客户端内用。
- Nous 免费仍仅 `upstage/solar-mini-4-5:free`。Kilo 匿名 200 次/小时/IP，含 INTELLECT-4、Nemotron 系、Beam Contributor、Glyph Cluster。
- Command Code 现役 3 款免费：Glyph Cluster（256K）、Flint 1.1（262K）、Beam 1.0 Contributor（1M），各 1000 次/日；Crux Alpha 已于 12/22 00:00 UTC 结束。Provider API 需 GOAT/Pro/Max 或 credits，Go 仅客户端。

## 量大能用

- 七牛 Conatus：实名每日 **1 亿 Token**（单笔充值 >100 元升 10 亿/日），1M 上下文 / 128K 输出，12/31 23:59 止，当日清零、不自动转付费。
- Google AI Studio：Gemini Helium / 4 Hydrogen / 3.8 Flash 有官方免费层；Helium 为 12/18 新主力，freellm 榜首 94 分。
- 新源组合：Inferaft 500 万/日 DS V4.1 Flash + cheapllm.shop Qwen4-35B-A3B 1M 图文无小时上限 + Plugsky 100 次/日；均为中转，先小额验证。
- 国内常驻：智谱 GLM-4.7-Flash / 4.6V-Flash 长期免费；硅基流动 9B 及以下永久免费 + 实名 16 元券；腾讯云 TokenHub 每模型 100 万 Token（12/31 止）。

## 价格与口径

- OR 本期 8 笔调价：GLM-5.3-Flash 输入 +47% / 输出 +140%；Inkling-2-Mini 双降约 60%；Qwen3.5-35B-A3B 输入 −57% / 输出 −25%；GPT-5.6-Sol 双降 9%。
- freellm.net **525+ / 31 家 / 245 verified**（12/23，Gemini Helium 94、GLM5.3free 90、G4 Hydrogen 89）；llmperks 219 免费模型 / 286 端点 / 17 家。Coarena 缩至 7 款目录 / 4 款 $0，BlockRun 可用 $0 仅 2 款。
- 价格单位美元/百万 token；第三方聚合站普遍滞后，额度一律回官方接口与控制台核。
