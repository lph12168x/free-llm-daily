# 免费大模型日报 · 2026-12-15

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **GLM-5.3 免费空降 OpenRouter**：智谱 GLM-5.3（`glm-5.3-20260816`，8/18 发布）今日以免费档重新出现在 OR 官方接口——`z-ai/glm-5.3:free` 与 `~z-ai/glm-latest:free`，输入 $0 / 输出 $0、1,048,576 token 上下文、支持推理/工具调用，Artificial Analysis 智能指数 32（GPQA Diamond 91.7%、AutomationBench 62.2%、Terminal-Bench 4.1 40.9%），主打复杂软件工程与长程智能体任务。免费档 20 次/分、50 次/天（充值 $10 升 1000 次/天、00:00 UTC 重置）；同款 Together AI（GLM-5.3-FP8）亦 fair-use 免费。OR 零价池随之 14→16、`:free` 11→13。
2. **DeepSeek V4.1 Flash 1214 上架三池（付费）+ OR 价格线 37 笔震荡**：OR 466→469（+GLM-5.3 两款免费档 + DeepSeek 1214 付费）；Zen 128→129（+`deepseek-v4.1-flash-fast`）；Nous 412→413（+`deepseek/deepseek-v4.1-flash-1214`）。价格线涨——`~deepseek-flash-latest` 输入 +208%、`deepseek-v4.1-flash` 输出 +141%、`~glm-flash-latest` 输出 +126%、`kimi-k3` 输出 +112%；降——`qwen3.8-27b` 输入 −92%（$0.45→$0.035）、`deepseek-v4.1-flash-1017` 输入 −88%、`kimi-k3` 输入 −87%、`glm-5.3-flash` 输入 −43%。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 466 → 469 | 零价 14 → 16 / `:free` 11 → 13 |
| OpenCode Zen | 128 → 129 | 免费 10 平 |
| Nous Portal | 412 → 413 | `:free` 1 平 |

- OR +GLM-5.3 两款免费档 + DeepSeek 1214（付费），无退场；现役 13 款 `:free`：GLM 5.3 / ~GLM latest / Muse Ember 1.1 / Flint Latest / Flint 1.1 / Toolcall / LFM3-1.7B / Nemotron 四款 / Gemma 4 两款；另 3 款零价无后缀（Lyria 3 Pro/Clip、Free Router）。免费档限速 20 次/分、50 次/天（充值满 $10 升至 1000 次/天）。
- Zen +`deepseek-v4.1-flash-fast`（接口未标 pricing、须客户端内实测），无退场；现役免费 big-pickle / deepseek-v4.1-flash / flint-v1.1 / hy4-flash / iceman / jev-1.13 / mimo-v2.6-flash / muse-ember-1.1 / nemotron-3.5-lightning / nemotron-3.5-super-vl / subq-savant-1.4 等，限时免费、须客户端内用；「在列 ≠ 可调用」延续第 6 日。
- Nous +`deepseek/deepseek-v4.1-flash-1214`（付费）；现役免费仅 `upstage/solar-mini-4-5:free`（524K）。

## 第三方口径（12/14 更新）

- freellm.net 521+ / 31 家 / 239 verified：榜首 Gemini 4 Hydrogen（92）、Z.ai GLM 5.3 free（91）、Muse Ember 1.1 free（89）、Kimi K3.1 Pro（89）。
- llmperks 记 GLM-5.3 免费于 OR + Together AI 两家、20 req/min·50 req/day。
- 第三方全网目录与官方接口口径不同，仅作动态参考。

## 羊毛收口

- Muse Ember 1.1：免费今日最后一天（官方 changelog 明确 free through 12/15），明日 $0.07/$0.35
- 天翼 AI 10 亿券：今日 12/15 截止（Xing4.1-Preview 专享）
- Perplexity：$0 档今日止
- 硅基流动 Xing4.1：限免今日收口（12/16–20 转 2 折）
- 七牛 conatus：每日 1 亿至 12/31；Fortytwo 免费跑 DS V4.1 Flash 1017（10 次/分、250 次/时）

## 现役免费强模

- OR `z-ai/glm-5.3:free`（AA 32、1M，今日新上架）
- OR `meta/muse-ember-1.1:free`（AA 41、1M、150 RPM，今日最后一天）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `scaledown/toolcall:free`（BFCL v3 93%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- G4 Hydrogen（Google AI Studio Free Tier 全免）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 `:free`）

## 其他

- 第三方「全网目录」口径与官方接口不同：榜首、verified 数等来自第三方日报，仅作动态参考；聚合站普遍滞后或误标，一律回官方接口核。
- 价格单位为美元/百万 token，按接口原始值换算；额度与截止日以各官方页面实时显示为准；免费池日内会波动，建议用前复核。

## 前瞻

12/16–20 硅基流动 Xing4.1 转 2 折 · 12/21 千帆双十二收官 · 12/24 GLM Coding Plan Flash 五折止 · 12/31 讯飞 8 限免位 10:00 + SCNET + Openference + 七牛 conatus + Fish Audio + TokenHub + Zen Gemini Flash 5 折 + Hy4 flash 集中收口。
