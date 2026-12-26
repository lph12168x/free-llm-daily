# 免费大模型日报 · 2026-12-26

> 13:10 快照 · 官方接口与官方页面 · 免费池日内会波动

## 今日值得看

- **智谱 ZCode 圣诞 1 亿 GLM-5.4 Token**：每账号分两轮发放，首轮 12/25 21:00 已开、**第二轮 12/27 00:00**；仅在 ZCode 客户端 Start Plan 中使用至 **12/28 09:00**，每账号每设备限领一次、先到先得。
- **Command Code Crux Alpha 免费延至 1/5**：官方定价页更正旧口径（原 12/22），`crux-alpha:free` 至 **1/5 00:00 UTC**；`glyph-cluster:free`、`flint-v1.1:free`、`beam-contributor:free` 各 1000 次/日。
- **今日截止与 OpenFence 口径更正**：WorkBuddy 国际版客户端手动切 Kimi-K3.2-Flash **0 积分今日截止**，TRAE 中国版新户限免已于 12/26 00:00 结束。OpenFence 官方免费页现仅 **2 款**：`DeepSeek-V4.1-Flash-1214-Free`（至 2027/1/31）、`Qwen4-35B-A3B-Uncensored-Free`（**12/31 止**）；1017-Free 于 12/22 已结束。须 `stream:true`、无套餐账号 ≥$1 余额（不扣）、共享 30 RPM。

## 实时接口清点（vs 12/25）

| 通道 | 总量变化 | 免费席 |
|---|---|---|
| OpenRouter | 489 → 491 | 零价 18 / `:free` 14，均持平 |
| OpenCode Zen | 145 → 145 | 免费 10，持平 |
| Nous Portal | 430 → 432 | `:free` 1，持平 |
| Kilo Gateway | 479 → 481 | `isFree` 15，持平 |

- 三池同日 +`moonshotai/kimi-k3.2-flash`（$0.30/$1.20、1M 图文视频、缓存 $0.006）与 +`tencent/hy4.1-flash:tee`（$0.15/$0.60），均为付费档。
- OR 现役 14 款 `:free` 含 INTELLECT-4、GLM 5.3、Nemotron 系 4 款、Gemma 4 两款、Flint 1.1 / Latest、Toolcall、Particle-1、LFM3-1.7B；另 4 款零价无后缀（Lyria 3 Pro/Clip、Lyria 4、Free Router）。
- Zen 免费席：Big Pickle、DeepSeek V4.1 Flash、Flint 1.1、Hy4 Flash、Iceman、Jev 1.13、MiMo V2.6 Flash、Muse Ember 1.1、Nemotron 3.5 Lightning / Super VL；页面列的 `tidepool-alpha-free` 以接口为准。免费聊天模型仅 OpenCode 客户端内用。
- Nous 免费仅 `upstage/solar-mini-4-5:free`（524K）；Hermes 免费层灰度提供 `nous/welcome` 单模型免 Key 体验。Kilo 匿名约 200 次/小时/IP。

## 量大能用

- 七牛 Conatus：实名每日 **1 亿 Token**（充值后最高 10 亿/日），1M 上下文 / 128K 输出，12/31 23:59 止，当日清零。
- 腾讯云 TokenHub：语言与多模态理解模型各 **100 万 Token**，领取后 1 年有效，领取截止 12/31；WorkBuddy 内 Hy4.1 flash 限免至 2027/1/31。
- Google AI Studio：Gemini Helium（AA 94）、4 Hydrogen（90）、3.8 / 3.6 Flash、Gemma 4 免费；4 Carbon / Neon / 3.1 Pro 不免费，免费层数据用于改进产品。
- 国内与任务型：智谱 GLM-4.7-Flash / 4.6V-Flash 永久免费；硅基流动小模型与嵌入/OCR 免费 + 16 元券（12/31 止）；ScaleDown 5 款约束解码模型 12 月无限免费（12/31 止，非通用聊天）；AMD Token Factory 按日 pts 免费约 14 款。

## 价格与口径

- OR 9 笔调价：`deepseek/deepseek-v4.1-flash` 双降 62% / 59% 至 $0.05/$0.24，`v4.1-flash-1017` 输入 −54%，`gemma-4-26b-a4b-it` 双降 12%；反向 `deepseek-v4.1-flash-1214` 与 `~deepseek-flash-latest` 输入 +54%（$0.013→$0.020）、输出 −52%（$0.21→$0.10），`qwen3.5-397b-a17b` 双涨 11% / 20% 至 $0.50/$3.60。
- 临期：今日 WorkBuddy K3.2-Flash 0 积分；12/27 00:00 ZCode 第二轮；12/28 Inception Mercury API 关停（1 亿免费 Token 须用完）；12/31 七牛、TokenHub、ScaleDown、OpenFence Qwen4、硅基流动 16 元券；1/5 Command Code Crux Alpha。
- freellm.net **530+ / 31 家 / 206 verified**（12/26 目录，Gemini Helium 94 榜首）；llmlatency 12/26 核 42 家 API：7 家永久免费层（Gemini 97ms、OR 99ms TTFB 最快）、16 家新户赠额、9 家无免费。
- 价格单位美元/百万 token；第三方聚合站普遍滞后，额度一律回官方接口与控制台核。
