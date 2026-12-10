# 免费大模型日报 · 2026-12-10

> 13:20 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **OR 免费池收缩、全网反向扩军**：OR 官方接口 476→474，撤 `particle-ai/particle-1:free`（零价兼 :free）与 `tencent/hy4-preview`（付费），零价 15→14、`:free` 12→11，现役 11 款（Muse Ember 1.1 / Flint 1.1 & Latest / Toolcall / Nemotron 四款 / Gemma 4 两款 / LFM3-1.7B），另 3 款零价无后缀（Lyria 3 Pro/Clip、Free Router）。全网免费模型 229→231（+2）、端点 299（+5）、提供商 16；新上 4 款：`qwen3.8-flash-next:free`（AA 39.8、阿里云、昨日下线今日回炉、重进前五）、`gemini-3-flash:free`（AA 26.3 回炉）、`axon-1.8-flash:free`（UnoRouter 独家全新、51.2 万上下文）、`thinkingmachines/inkling-2-mini`（英伟达 Build 独家全新）。UnoRouter 一夜砍 9 增 6（89→94）；Muse Ember 1.1 丢 UnoRouter 路由、免费渠道 3→2（仅剩 OR + Zen）。
2. **Zen Flint 更名 + OR 价格线 15 笔震荡**：Zen 官方 Models 文档免费阵容仍 13 个，仅 `flint-40b-free`→`flint-v1.1-free`（更名，接口免费席 12 持平、限时免费、须客户端内用）；Gemini 3.8/3.7/3.6 Flash 5 折至 12/31。OR 价格线 15 笔：降——Nemotron 3 Ultra 双降 50%（$0.60/$2.40→$0.30/$1.20）、Nemotron 3.5 Lightning 双降 58%/38%、deepseek-v4-pro 输入 −47%、qwen3-235b 双降 36%/31%、glm-5.1 双降 33%；升——glm-5.3-flash 输入 +150%/输出 +85%、v4.1-flash-1017 输入 +125%、inkling 双涨 25%。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 476 → 474 | 零价 15 → 14 / `:free` 12 → 11 |
| OpenCode Zen | 116 → 116 | 免费 12 持平（Flint 更名） |
| Nous Portal | 414 → 414 | `:free` 1 持平 |

- OR −particle-1:free（零价兼 :free）−tencent/hy4-preview（付费），零新增；免费档限速 20 次/分、50 次/天（历史充值满 $10 升至 1000 次/天）。
- Zen flint-40b-free→flint-v1.1-free（更名非增减）；现役 12 款（big-pickle / deepseek-v4.1-flash / flint-v1.1 / hy4-flash / iceman / jev-1.13 / mimo-v2.6-flash / muse-ember-1.1 / nemotron-3.5-lightning / nemotron-3.5-super-vl / seaglass-alpha / subq-savant-1.4）；官方文档列 13 个含已撤 tidepool（滞后）。
- Nous 零进出，现役免费仅 `upstage/solar-mini-4-5:free`（524K）；第三方 perq 仍标已撤的 Tinsel Alpha（滞后）。

## 价格线（15 笔）

- 降：`nemotron-3-ultra-550b-a55b` 双降 50%（$0.60/$2.40→$0.30/$1.20）、`nemotron-3.5-lightning` 双降 58%/38%（$0.06/$0.16→$0.025/$0.10）、`deepseek-v4-pro` 输入 −47%（$0.89→$0.4733）、`deepseek-v4-pro-0813` 输入 −56%（$0.2956→$0.1294）、`qwen3-235b-a22b-2507` 双降 36%/31%（$0.14/$0.80→$0.09/$0.55）、`glm-5.1` 双降 33%（$1.40/$4.40→$0.9394/$2.9524）、`~glm-flash-latest` 输入 −11%。
- 升：`glm-5.3-flash` 输入 +150%/输出 +85%（$0.042/$0.184→$0.105/$0.34）、`deepseek-v4.1-flash-1017` 输入 +125%/输出 +25%（$0.02/$0.20→$0.045/$0.25）、`thinkingmachines/inkling` 双涨 25%（$1.00/$4.05→$1.25/$5.0625）、`qwen3.5-27b:tee`/`qwen3.8-27b:tee` 输出各 +15%、`deepseek-v4-flash-0731` 输入 +31%/输出 −33%。

## 新羊毛

- ZCode：每日 3 亿 GLM-5.3-Flash 连续 16 天未发；周末包 12/11 19:00 开领、23:00 生效、12/14 09:00 清零（上轮仅 1 亿、限量）
- WorkBuddy DeepSeek V4.1 Flash：国际版客户端 0 倍率限免至 12/14（今日第 10 天、剩 4 天）
- AutoClaw：新一周福利迟到十天；新用户注册 2 亿 Token 官网在挂
- 七牛 conatus：实名每日 1 亿至 12/31（单笔充 100 升 10 亿）
- Gemini API Free 档、GitHub Copilot Free（每月 2000 次补全、Haiku 4.5 + GPT-5 mini）：长期可用

## 现役免费强模

- OR `meta/muse-ember-1.1:free`（AA 41、1M、228 tok/s，12/15 前免费，今日首选）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（1M、今日双降 50%）
- OR `scaledown/toolcall:free`（BFCL v3 93%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 `:free`）

## 全网免费榜前十（AA 指数）

GLM 5.3（44.8）> Step 5 Preview（43.7）> GLM 5.3 Flash（41.8）> Gemini 3.8 Flash（40.9）> Qwen3.8 Flash Next（39.8）> DeepSeek V4.1 Flash 1017（39.5）> GPT-6 Luna（37.3）> DeepSeek V4 Flash（34.3）> Gemini 3.6 Flash（34.0）> Qwen3.8 27B（33.7）

## 其他

- llmperks：Muse Ember 1.1 两家免费（OR + OpenCode Zen，与官方一致）；全网端点 299、提供商 16
- 避坑：saibodan 仍把官方今日已撤的 `particle-ai/particle-1:free` 标为免费、perq 仍标已撤的 Tinsel Alpha——第三方普遍滞后，一律回官方核

## 前瞻

12/11 ZCode 周末包开领 · 12/12 Qoder MiniMax M4 限免收官 · 12/14 WorkBuddy 限免止 + ZCode 周末包清零 · 12/15 Muse Ember 1.1 免费结束转 $0.07/$0.35 + Perplexity $0 止 + 星辰 Xing4.1 收口 · 12/24 GLM Coding Plan 减半止 · 12/31 七牛 conatus + Fish Audio + TokenHub + Zen Flash 5 折。
