# 免费大模型日报 · 2026-12-25

> 13:10 快照 · 官方接口与官方页面 · 免费池日内会波动

## 今日值得看

- **TRAE 中国版 Kimi-K3.2-Flash 新用户限免今晚 23:59 止**：1M 上下文、原生图片/视频输入，仅客户端内置模型、非独立 API 额度；老用户按 0.13x 积分倍率消耗。
- **Claude 老订阅免费额度重置 15:59 前须手动启用**：Settings → Usage，逾期作废；假期用量按一半计入 5 小时与周上限（≈2 倍）至 2027/1/4 08:00，不含 API 与额外点数。
- **OpenFence 4 款零价 + AMD Token Factory 持续免费**：前者含 DeepSeek-V4.1-Flash-1214-Free（免费至 2027/1/31）、1017-Free 与两款 Uncensored-Free（至 12/31），须 `stream:true` 且无套餐账号需 ≥$1 余额（不扣）；后者中国站一把 `rc-` Key 覆盖约 14 款、按日 pts 限额不扣 credits，12/25 将 Inkling-2-Mini 标为 retired。均只宜原型。

## 实时接口清点（vs 12/24）

| 通道 | 总量变化 | 免费席 |
|---|---|---|
| OpenRouter | 490 → 489 | 零价 18 / `:free` 14，均持平 |
| OpenCode Zen | 145 → 145 | 免费 10，持平 |
| Nous Portal | 432 → 430 | `:free` 1，持平 |
| Kilo Gateway | 480 → 479 | `isFree` 15，持平 |

- 收缩全部为付费档：OR 撤 `thinkingmachines/inkling-small`；Nous 撤 `qwen/qwen3-30b-a3b-instruct-2507` 与 `thinkingmachines/inkling-small`；Kilo 撤 `moonshotai/kimi-k2.7-code-highspeed`。
- OR 现役 14 款 `:free` 含 INTELLECT-4、GLM 5.3、Nemotron 系 4 款、Gemma 4 两款、Flint 1.1 / Latest、Toolcall、Particle-1、LFM3-1.7B；另 4 款零价无后缀（Lyria 3 Pro/Clip、Lyria 4、Free Router）。
- Zen 免费席：Big Pickle、DeepSeek V4.1 Flash、Flint 1.1、Hy4 Flash、Iceman、Jev 1.13、MiMo V2.6 Flash、Muse Ember 1.1、Nemotron 3.5 Lightning / Super VL；页面列的 `tidepool-alpha-free` 以接口为准。免费聊天模型仅 OpenCode 客户端内用。
- Nous 免费仍仅 `upstage/solar-mini-4-5:free`（524K）；$0 档是否需 Stripe 绑卡各源口径冲突。Kilo 匿名 200 次/小时/IP。

## 量大能用

- 七牛 Conatus：实名每日 **1 亿 Token**（充值后最高 10 亿/日），1M 上下文 / 128K 输出，12/31 23:59 止，当日清零。
- 腾讯云 TokenHub：语言与多模态理解模型各 **100 万 Token**，领取后 1 年有效，领取截止 12/31；WorkBuddy 内 Hy4.1 flash 限免至 2027/1/31。
- Google AI Studio（12/25 复核）：Gemini Helium、4 Hydrogen、3.8 / 3.6 Flash、Gemma 4 免费；4 Carbon / Neon / 3.1 Pro 不免费，免费层不支持搜索接地。
- 国内常驻：智谱 GLM-4.7-Flash / 4.6V-Flash 永久免费；硅基流动小模型与嵌入/OCR 免费 + 16 元券（12/31 止）；火山方舟每日最高 500 万。

## 价格与口径

- OR 12 笔调价：`z-ai/glm-5.3` 输入 $0.45→$0.0774（−83%）、输出 $2→$1.554；`google/gemma-4-31b-it` 双降 65% / 71%；`llama-3.1-8b-instruct` 双降 60%；反向 `deepseek-v4-pro-0813` 与 `~deepseek-pro-latest` 双双翻倍至 $1.32/$3.96，`deepseek-v4.1-flash-1214` 输出 $0.10→$0.21。
- 临期：12/25 23:59 TRAE K3.2-Flash；12/28 Inception Mercury API 关停（1 亿免费 Token 须用完）；12/31 七牛、TokenHub、ScaleDown 5 款任务模型、OpenFence 三款、硅基流动 16 元券。
- freellm.net **524+ / 31 家 / 247 verified**（12/24 目录，Gemini Helium 94 榜首）；gravity.fast 12/25 核验 OR 12 款免费文本模型、11 家有可核实免费 API 档、7 家无免费档（GitHub Models 已退役、Mistral / HF 免费月额取消）。
- 价格单位美元/百万 token；第三方聚合站普遍滞后，额度一律回官方接口与控制台核。
