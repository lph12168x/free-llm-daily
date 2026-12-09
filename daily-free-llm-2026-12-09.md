# 免费大模型日报 · 2026-12-09

> 13:22 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **Meta Muse Ember 1.1 免费空降三池**：12/08 16:05 UTC（北京 12/09 00:05）发布，AA 智能指数 41（1.0 为 36、Haiku 5.5 为 37、GPT-6 Luna 28）、Terminal-Bench 4.1-AA 54.0、智能体四项测试全第一（AutomationBench-AA 42.2、Agents' Last Exam 66.4），1M 上下文 / 524K 输出、支持图/音/视频/文档输入与工具调用。三池同日上架免费：OR `meta/muse-ember-1.1:free`（双 provider Google Vertex 212 tok/s + Meta 228 tok/s、P50 1.78s、uptime 99.99%）、Zen `muse-ember-1.1-free`、UnoRouter `muse-ember-1.1:free`；OR 页面 Kilo Code 以 7.36B tokens 居用量榜首。免费至 12/15，之后 $0.07/$0.35（较 1.0 降 30%、缓存读降 50%、长提示无加价）。
2. **Tinsel Alpha 三池退场 + Qoder CN 限免 MiniMax M4**：隐身零价模型 Tinsel Alpha 同步撤出 OR / Zen / Nous，12/06 上架存活约 4 天。Qoder CN 12/08 01:00–12/12 24:00 限免 MiniMax M4（2.74T/66B 激活、1M 多模态、0 倍率、免领取、每日专属额度、超额 0.16 倍率八折）；星辰 Xing4.1-Preview 硅基流动免费至 12/15（12/16–20 转 2 折）；今日 11:51 无问 AI 兑换码清零。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 470 → 476 | 零价 15 持平 / `:free` 11 → 12 |
| OpenCode Zen | 111 → 116 | 免费 12 持平 |
| Nous Portal | 409 → 414 | `:free` 1 持平 |

- OR +muse-ember:free（零价）+ gemini-nano-banana-3 / 2.1:batch + 5 款 `:tee`（gemma-4-31b / qwen3.5 / 3.6 / 3.8-27b）+ ergo-1.0:tee（付费），−stealth/tinsel-alpha（零价）−glm-5.2:tee；现役 12 款 `:free`（Muse Ember 1.1 / Flint 1.1 & Latest / Toolcall / Nemotron 四款 / Gemma 4 两款 / LFM3-1.7B / Particle-1），另 3 款零价无后缀（Lyria 3 Pro/Clip、Free Router）。
- Zen +muse-ember-1.1-free（免费）+qwen3.8-omni-flash +seedance-2.5/flash +veo-3.1/fast（付费视频档）−tinsel-alpha-free；免费 12 款换血不减，须客户端内用。
- Nous +7 全付费（gemini-nano-banana-3/2.1:batch + 5 款 `:tee`）−tinsel-alpha −glm-5.2:tee；Tinsel Alpha 三池退场。

## 价格线（19 笔）

- 降：`qwen4-35b-a3b` 双降 60%（$0.06/$0.36→$0.024/$0.144）、`qwen3.7-plus` 双降 31%、`qwen3.8-flash` 双降 25%/19%、`deepseek-v4-flash-0731` 输入 −24%、`qwen3.6-35b-a3b` 输入 −10%。
- 升：`inkling-2-mini` 双涨 142%（$0.0248/$0.099→$0.06/$0.24）、`nemotron-3-ultra-550b` 输入 +140%、`deepseek-v4.1-flash` 输入 +139%、`qwen3-coder-30b` 双涨 114%、`glm-5.3-flash` 输出 +135%、`gemma-4-26b-a4b-it` 输入 +72%/输出 +41%。

## 新羊毛

- Qoder CN：12/08 01:00–12/12 24:00 限免 MiniMax M4（2.74T/66B、1M 多模态、0 倍率、免领取、每日专属额度、超额 0.16 倍率八折续用）
- 电信星辰 Xing4.1-Preview（285B/17B、1M）：硅基流动免费至 12/15、12/16–20 转 2 折
- 七牛 conatus：实名每日 1 亿至 12/31（单笔充 100 升 10 亿）
- 商汤 SenseNova Token Plan：公测全免、每模型 1500 次/5h、60 RPM
- 阿里百炼：7000 万 Token（70+ 模型各 100 万、90 天有效）；讯飞 Spark Lite 永久 $0

## 现役免费强模

- OR `meta/muse-ember-1.1:free`（AA 41、1M、228 tok/s，12/15 前免费，今日首选）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（1M）
- OR `scaledown/toolcall:free`（BFCL v3 93%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 `:free`）

## 其他

- aitujian 免费 AI API 额度总表（12/9）：167 条（大陆 26 / 海外 141）、OR 免费库 12 款
- llmperks：Muse Ember 1.1 三家免费（OR / UnoRouter / OpenCode Zen，与官方一致）
- 避坑：tokenmargin、aitujian 仍把官方 12/07 已撤免费席的 `baidu/ernie-5.5-flash-preview:free` 标为免费——第三方普遍滞后，一律回官方核

## 前瞻

12/10 腾讯云 DeepSeek-V4-Flash 下线 · 12/12 Qoder MiniMax M4 限免收官 · 12/14 WorkBuddy 限免止 · 12/15 Muse Ember 1.1 免费结束转 $0.07/$0.35 + Perplexity $0 止 + 星辰 Xing4.1 收口 · 12/24 GLM Coding Plan 减半止 · 12/31 七牛 conatus + Fish Audio + TokenHub + Zen Flash 5 折。
