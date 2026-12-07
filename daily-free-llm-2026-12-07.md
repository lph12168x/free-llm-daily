# 免费大模型日报 · 2026-12-07

> 13:16 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **ERNIE 免费席退场，唯一中国免费档消失**：OpenRouter 撤 `baidu/ernie-5.5-flash-preview:free`，仅留付费版 $0.28/$1.13 每百万（缓存 $0.028），`:free` 池 12→11、零价 16→15；Nous 上架付费版并撤 `tencent/hy4-preview`（总量 404 持平、`:free` 1 席），Zen 110/免费 12 零进出。价格线：`glm-5.3-flash` 输入 −76%/输出 −84%（$0.15/$0.50→$0.0356/$0.0815）、`gemma-3-27b` 输出 −64%、`deepseek-v3.2` 输出 −47%，反向 `v4-pro-0813` / `~deepseek-pro-latest` 输入各 +130%。
2. **榜首易主 · 全网收缩**：Grok 4.7（AA 46.4）回归两天即下线，GLM 5.3（AA 44.8）重回第一、GLM 5.2 新进前十；UnoRouter 砍 7 路由（98→91），Together AI 以 98 款反超成免费模型最多提供商；全网模型 235→230、端点 302→295、提供商 17。
3. **今晨兑现**：ZCode 周末包 1 亿 GLM-5.4 今晨 09:00 作废、每日 3 亿 GLM-5.3-Flash 连 14 天未发放（下轮 12/11）；腾讯云 hy4-preview 0 点下线切 hy4、SiliconFlow 同步撤端点。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 464 持平 | 零价 16 → 15 / `:free` 12 → 11 |
| OpenCode Zen | 110 持平 | 免费 12 持平 |
| Nous Portal | 404 持平 | `:free` 1 持平 |

- OR −`ernie-5.5-flash-preview:free` +同名付费版（一进一出）；现役 11 款 `:free`（Flint 1.1/Latest、Toolcall、Nemotron 四款、Gemma 4 两款、Particle-1、LFM3-1.7B），另 4 款零价无后缀（Tinsel Alpha、Lyria 3 Pro/Clip、Free Router）。
- Zen 零进出；官方 Console 清单仍列 13 项（含接口已撤的 tidepool，滞后）；llmperks 今日下线 big-pickle 但官方仍列免费。
- Nous +ERNIE 付费 −hy4-preview；Tinsel Alpha 零价无 `:free` 后缀、不计席。

## 全网两进七出

- 在线免费模型 230（−5）/ 端点 295（−7）/ 提供商 17。
- 新上（均 UnoRouter 回炉）：Gemini Robotics ER 2 Preview、Muse Glimmer 30B（均 13.1 万上下文、无 AA）。
- 下架：Grok 4.7（原榜首 AA 46.4）、Gemini 3.1 Flash Lite / 2.5 Flash（一日游）、Xing4.0 29B A4B、GLM 4.5 Flash（回炉仅三天）、Big Pickle、L3 8B Stheno V3.2。
- 免费榜前十：GLM 5.3 44.8 > Step 5 Preview 43.7 > GLM 5.3 Flash 41.8 > Gemini 3.8 Flash 40.9 > DS V4.1 Flash 1017 39.5 > GPT 6 Luna 37.3 > DS V4 Flash 34.3 > Gemini 3.6 Flash 34.0 > Qwen 3.8 27B 33.7 > GLM 5.2 33.7。

## 新羊毛

- WorkBuddy：DeepSeek V4.1 Flash 国际版客户端 0 倍率限免至 12/14（今日第 7 天，国内版无）
- ZCode：周末包今晨 09:00 清零、下轮 12/11；GLM Coding Plan 的 GLM-5.3-Flash 消耗减半至 12/24
- AutoClaw：新一周福利迟到 7 天，注册仍领 2 亿 tokens
- 七牛 conatus：实名每日 1 亿（至 12/31）；minekuai 每日 5000 万；讯飞 Loomy 每日 5000 积分；SCNet 新客 1000 万

## 现役免费强模

- OR `stealth/tinsel-alpha`（1M、零价，大陆/EU 不可用）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（1M）
- OR `scaledown/toolcall:free`（工具调用专精、1M、BFCL v3 93%）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 :free）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- 智谱 `glm-4.7-flash` / `glm-4.5-flash`（长期免费）

## 其他

- llmlatency（12/7）：42 家 API 中 7 家永久免费层（OR/Cohere/Novita/Groq/Z.AI/Gemini/SenseNova）、16 家新户一次性额度，OR TTFB 64ms 最快
- freellm.net 517+ / 31 家 / 235 verified（12/6 更新，G4 Hydrogen 92 榜首）
- 避坑：第三方聚合站普遍滞后或误标（本期 freellm.net / llmprices 仍把已撤 `:free` 的 ERNIE 标为免费、Zen 文档页仍列 tidepool），一律回官方核

## 前瞻

12/8 SWE-2.1 免费止 + Kimi 科研首批 · 12/9 无问码清零 · 12/11 ZCode 下一轮周末包 · 12/14 WorkBuddy 限免止 · 12/15 Perplexity $0 止 + 星辰 Xing4.1 收口 · 12/24 GLM Coding Plan 减半止 · 12/31 七牛 conatus + Fish Audio + TokenHub + Zen Flash 5 折。
