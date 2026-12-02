# 免费大模型日报 · 2026-12-02

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **OR 免费池换血，新增工具专精免费模型**：连续 4 期零进出后，新增 `scaledown/toolcall:free`（约束解码模型 CDM，只在给定工具内选函数填参数、不生成普通文本；1M 上下文 / 900K 输出、零价；BFCL v3 单工具 93% / 多工具 91%、无效输出 0%、中位延迟 748ms；免费层 20 次/分、50 次/日，充值满 $10 升至 1000 次/日）；撤 `particle-ai/particle-1:free`。同款在 Vercel AI Gateway / Kilo Code 亦免费。
2. **亚马逊 Ergo 1.0 开源旗舰上架**：AWS 于 re:Invent 发布，1.1T 总参 / 55B 激活、1M 上下文 / 128K 输出、MoE 256 专家，DeepSWE 74.2 / AutomationBench-AA 70.0，权重上 HF 可自部署、Bedrock Turbo 达 2200 tok/s；OR + Nous 同日上架，$1/$3 付费非免费。
3. **Gemini 4 翻倍在 OR 接口落地**：Carbon/Argon $2/$10 → $4/$20（batch 同步翻倍），昨日接口滞后已修正；GPT-5.6 Sol 系 +25%/+50%，`glm-5.3-flash` 限免价回吐 +321%/+513%；反向 `gpt-oss-120b` 输入 −40%、`qwen3.6-27b` 双降 22%/38%。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 472→468（+toolcall:free +Ergo 付费，−particle-1:free / gemini-2.5 系 / ling-3.2-flash 等） | 零价 13 / `:free` 10（换血） |
| OpenCode Zen | 109 → 108（撤 beam-free） | 10 款（须客户端内用） |
| Nous Portal | 411 → 409（+Ergo，−gemini-2.5 系 / ling-3.2-flash） | `:free` 2（step-3.7-flash / solar-mini4） |

OR 现役 10 款 `:free`：Toolcall / Nemotron 3 Ultra / 3.5 Lightning / 3.5 Super VL / 3 Nano Omni、Gemma 4 31B/26B-A4B、ERNIE-5.5-Flash-Preview、Flint、LFM3-1.7B；另 3 款零价无后缀。价格线 16 笔：Gemini 4 Carbon/Argon 及 `~latest` 翻倍、GPT-5.6 Sol +25%/+50%、`glm-5.3-flash` +321%/+513%；反向 `gpt-oss-120b` −40%/−25%、`qwen3.6-27b` −22%/−38%、`nemotron-3.5-lightning` −29%/−20%。

## 现役免费强模

- Zen `deepseek-v4.1-flash-free`（AA 39.5，zero-retention，客户端内用）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（AA 22.9 / 1M）
- OR `scaledown/toolcall:free`（工具调用专精、1M、BFCL v3 93%）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- 智谱 `glm-4.7-flash`（30B/3B 激活、200K 长期免费）
- 硅基流动 `Xing4.1-Preview`（285B / 1M，免费至 12/15）
- 七牛 `qiniu/conatus-free`（1M/128K，实名每日 1 亿至 12/31）

## 其他

- freellm.net 516+ / 31 家 / 234 verified（11/30 更新）
- NVIDIA Build 免费 serverless 17 款（GLM-5.3-Flash、Step 5 Preview、Nemotron 3 Ultra 等，仅开发用途）
- Command Code MOAT 会员免费无用量上限、70% 批发折扣（黑五 DS V4.1 Flash / GLM-5.3-Flash 80% off）
- 商汤 SenseNova Token Plan 公测全免；硅基流动 $200 试用（90 天有效）；火山引擎每日 200 万

## 前瞻

12/4 SWE-2 Flash 免费截止 · 12/7 火山 glm-5.4 到期 · 12/8 Kimi 科研首批 · 12/15 星辰 Xing4.1 收口 · 12/31 七牛 conatus + Zen Flash 5 折 + TokenHub。
