# 免费大模型日报 · 2026-12-14

> 09:44 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **GPT-6.3 Astra 发布并同日上架 OR / Zen / Nous 三池**：OpenAI 12/11 推出新旗舰 `gpt-6.3-astra`（距上代仅 24 天），原生音视频理解 + Codex/Responses API「持续模式」（复杂任务可连续运行超一天）、1.05M 上下文、知识截止 2026-05-18。Terminal-Bench 4.1 得分 67.3%，高于 Claude Fable 5.2（65.8%）与 Gemini 4 Neon（61.2%），单任务成本 $4.40 不到 Fable（$49.98）的 1/10。API 刊例价与 6.2 持平：输入 $8 / 输出 $40 / 缓存输入 $0.40（每百万 token），订阅额度提至 3 倍。付费模型，免费用户不在开放名单（免费版/Go 仍是 GPT-6 Luna）。OR 目录同步大清洗：撤 gpt-5-image / gpt-5-pro / o3 / o3-pro / tencent/hy3 等 10 款付费档，仅 +Astra 正价与 :batch。
2. **三池免费池基本零进出 + OR 价格线 48 笔震荡**：OR 474→466（−8 全为付费清理，零价 14 与 `:free` 11 全平）；Zen 117→128（+11 以 TTS/语音转写/图像付费档为主 + Astra，免费席 12→11、撤 `seaglass-alpha-free`）；Nous 414→412、`:free` 1 持平。价格线涨——`kimi-k3` 输入 +681%（$0.19→$1.50）、`qwen3.8-27b` 输入 +650%、`deepseek-v4.1-flash-1017` 输入 +567%/输出 +380%、`~deepseek-pro-latest` 双涨 296%、`inkling-2-small` 双涨 100%；降——`nemotron-3.5-lightning` 输入 −60%/输出 −44%、`glm-5.2` 输出 −58%、`muse-glimmer-30b` 输入 −57%、`kimi-k3` 输出 −53%、`glm-5.3-flash` 双降 30%/29%。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 474 → 466 | 零价 14 平 / `:free` 11 平 |
| OpenCode Zen | 117 → 128 | 免费 12 → 11（撤 seaglass-alpha-free） |
| Nous Portal | 414 → 412 | `:free` 1 平 |

- OR −8 全是付费档清理（gpt-5/o3 系 + tencent/hy3），免费名额零进出；现役 11 款 `:free`：Muse Ember 1.1 / Flint Latest / Flint 1.1 / Toolcall / LFM3-1.7B / Nemotron 3 Ultra / 3.5 Lightning / 3.5 Super VL / 3 Nano Omni / Gemma 4 两款；另 3 款零价无后缀（Lyria 3 Pro/Clip、Free Router）。免费档限速 20 次/分、50 次/天（充值满 $10 升至 1000 次/天）。
- Zen +11 以付费档为主（gemini-3.8 Flash TTS / gemini-transcribe-1 / grok-voice-tts / kokoro-82m / seedream-5.5 / sonic-3 / voxtral-whisper 转写系 / gpt-6.3-astra），−gpt-5-nano、−seaglass-alpha-free；现役 11 款免费（big-pickle / deepseek-v4.1-flash / flint-v1.1 / hy4-flash / iceman / jev-1.13 / mimo-v2.6-flash / muse-ember-1.1 / nemotron-3.5-lightning / nemotron-3.5-super-vl / subq-savant-1.4），限时免费、须客户端内用；第三方记「在列 ≠ 可调用」延续第 5 日，以接口实测为准。
- Nous 加 Astra + nemotron-3.5-embed、撤 gpt-5-pro / o3 / o3-pro / hy3 等付费档；现役免费仅 `upstage/solar-mini-4-5:free`（524K）。

## 第三方口径（12/14 日报）

- NVIDIA NIM 免费端点 39→34，撤 5 个 `nemotron-3.5` 解析/嵌入/重排工具位，对话位一个没动、目录总数持平。
- 千问 `decision-model-preview` 官方标注下线日＝今日；OR 在列 466、Kilo 465、OrcaRouter 213。
- 全网免费榜首仍 Grok 4.7（AA 46.4、UnoRouter 独家，12/11 口径）。

## 羊毛收口

- Muse Ember 1.1：免费今日最后一天（Meta Research 标 12/15、开发者帖标 12/8–14，稳妥按今日前用完），明日 $0.07/$0.35
- ZCode 周末包：1 亿 GLM-5.4 今晨 09:00 已清零；每日 3 亿连续 18 天未发
- WorkBuddy DS V4.1 Flash：国际版客户端限免今日止
- 天翼 AI 10 亿券：明日 12/15 截止（Xing4.1-Preview 专享）
- 七牛 conatus：每日 1 亿至 12/31；Fortytwo 免费跑 DS V4.1 Flash 1017（10 次/分、250 次/时）

## 现役免费强模

- UnoRouter `grok-4.7:free`（AA 46.4、50 万上下文，独家榜首）
- OR `meta/muse-ember-1.1:free`（AA 41、1M、150 RPM，今日最后一天）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `scaledown/toolcall:free`（BFCL v3 93%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- G4 Hydrogen（Google AI Studio Free Tier 全免）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 `:free`）

## 其他

- 第三方「全网目录」口径与官方接口不同：NVIDIA 撤 5 工具位、千问 decision 今日下线、榜首 Grok 4.7 等来自第三方日报，仅作动态参考；聚合站普遍滞后或误标，一律回官方接口核。
- 价格单位为美元/百万 token，按接口原始值换算；额度与截止日以各官方页面实时显示为准。

## 前瞻

12/15 Muse Ember 1.1 免费结束转 $0.07/$0.35 + 天翼 10 亿券止 + Perplexity $0 档止 + 星辰 Xing4.1 收口 · 12/21 千帆双十二收官 · 12/24 GLM Coding Plan Flash 五折止 · 12/31 讯飞 8 限免位 10:00 + SCNET + Openference + 七牛 conatus + Fish Audio + TokenHub + Zen Gemini Flash 5 折 + Hy4 flash 集中收口。
