# 免费大模型日报 · 2026-12-16

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **OR 免费池 +2**：`scaledown/toolcall-fast:free` 与零价 `google/lyria-4` 上架，OR 469→473、零价 16→18、`:free` 13→14。Toolcall Fast 输入 100K / 输出 90K，只返回工具调用、`content` 恒为 `null`，厂商报 BFCL v3 单工具 93%、无效输出 0%，约 45 tok/s、首字 3.1s，免费档 20 次/分·50 次/天；不支持 `tool_choice:none`、stream 会 400 且无法拒绝。Lyria 4 token 零价但官方 API 按次 $0.10/首。
2. **谷歌双发**：Gemini Decision 2（AA 决策指数 79 并列第一、120–170ms、256K、文/图/音/视频/PDF，$0.10 输入 / $0 输出）在 Google AI Studio 提供 no-cost tier；OR 走 Decisions API。Lyria 4 支持 45 秒–5 分钟 48kHz 音乐与局部编辑，已上 Flow Music / Gemini API / AI Studio。两款均不计入零价池。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 469 → 473 | 零价 16 → 18 / `:free` 13 → 14 |
| OpenCode Zen | 129 → 129 | 接口免费席 11 平 |
| Nous Portal | 413 → 412 | `:free` 1 平 |

- OR +`toolcall-fast:free` + `lyria-4`（零价）+ 3 款付费（DS 1214 batch / qwen3.8-flash-next / juice-1），−`ling-3.0-flash-vl`。现役 14 款 `:free`：GLM 5.3 / ~GLM latest / Muse Ember 1.1 / Flint Latest / Flint 1.1 / Toolcall / Toolcall Fast / LFM3-1.7B / Nemotron 四款 / Gemma 4 两款；另 4 款零价无后缀（Lyria 3 Pro/Clip、Lyria 4、Free Router）。
- Zen 零进出；现役 big-pickle / deepseek-v4.1-flash / flint-v1.1 / hy4-flash / iceman / jev-1.13 / mimo-v2.6-flash / muse-ember-1.1 / nemotron-3.5-lightning / nemotron-3.5-super-vl / subq-savant-1.4，限时免费、须客户端内用；文档页 tidepool 仍滞后。
- Nous +qwen3.8-flash-next（付费），−elorian/glimpse −ling-3.0-flash-vl；免费仅 `upstage/solar-mini-4-5:free`（524K）。

## OR 价格线 33 笔

- 涨：`deepseek-v4.1-flash-1214` 输出 +500%（$0.10→$0.60）/输入 +88%（$0.08→$0.15）；`solar-mini-4-5` 双涨 200%（$0.01/$0.04→$0.03/$0.12）；`nemotron-3-ultra` 输出 +83%；`glm-5.3-flash` 输入 +76%。
- 降：`ling-3.1-flash` 双降 −75%（$0.30/$0.90→$0.075/$0.225）；`inkling-2-small` 双降 50%；`ds-v4.1-flash-1017` 输出 −50%；`glm-5.1` 双降 33%；`glm-4.7` 输入 −33%。

## 第三方口径（12/15–16）

- freellm.net 521+ / 31 家 / 239 verified（12/15 目录）：榜首 G4 Hydrogen 92、GLM 5.3 free 91、Muse Ember 89、Kimi K3.1 Pro 88。
- llmperks（12/16 02:44 UTC）智能体免费 119 款 / 15 家；llmprices 17 款零价、当日 22 笔变价（8 降 14 涨）。
- 第三方全网目录与官方接口口径不同，仅作动态参考。

## 羊毛 / 关闸

- Muse Ember 1.1：太平洋时间 12/15 23:59（北京 12/16 15:59）止免，之后 $0.07/$0.35
- 硅基流动 Xing4.1：免费昨夜结束，12/16–20 转 2 折（价目页免费模型 11→10）
- 天翼 10 亿券、Perplexity $0、腾讯云 Token Plan 5 折：昨夜止
- ScaleDown 5 款任务型模型 12 月全免 + 新户 5000 万；七牛 conatus 每日 1 亿至 12/31；智谱 GLM-4.7-Flash / 4.6V-Flash 长期免费；G4 Hydrogen 在 AI Studio 免费

## 现役免费强模

- OR `z-ai/glm-5.3:free`（AA 32、1M）
- OR `meta/muse-ember-1.1:free`（AA 41、1M，今日 15:59 止）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `scaledown/toolcall:free`（BFCL v3 93%）/ 新增 `toolcall-fast:free`
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- G4 Hydrogen（Google AI Studio Free Tier 全免）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 `:free`）

## 其他

- 第三方「全网目录」口径与官方接口不同：榜首、verified 数等来自第三方日报，仅作动态参考；聚合站普遍滞后或误标，一律回官方接口核。
- 价格单位为美元/百万 token，按接口原始值换算；额度与截止日以各官方页面实时显示为准；免费池日内会波动，建议用前复核。

## 前瞻

12/17 Qoder Bot 限免止 · 12/18 百炼 DeepSeek 闲时扩围 · 12/20–21 讯飞 Spark-X2.6 10 亿 / 火山 MiniMax M4 八折 · 12/21 千帆双十二 · 12/24 GLM Coding Plan Flash 五折止 · 12/31 讯飞 8 限免位 10:00 + SCNET + Openference + 七牛 conatus + Fish Audio + TokenHub + Zen Gemini Flash 5 折 + Hy4 flash 集中收口。
