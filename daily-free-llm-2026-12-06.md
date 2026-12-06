# 免费大模型日报 · 2026-12-06

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **付费目录大清洗、免费池零波动**：OpenRouter 472→464、Nous 413→404，两边各撤 8 款全付费（Mistral devstral-2512 / mistral-large（含2407）/ mistral-saba / mixtral-8x22b + OpenAI gpt-3.5-turbo-0613 / 16k / gpt-4）；llmprices 另记 Magnum v4 72B、Mancer Weaver、ReMM 13B 同退。**OR 零价 16 / :free 12、Zen 110 / 免费 12 全零进出**，薅免费不受影响。价格线 7 笔：gpt-oss-20b 输入 −82%/输出 −64%、deepseek-v4-pro 输入 +92%、deepseek-chat +24%/−13%、v4-flash-0731 +31%/−33%、kimi-k3.1-pro 输出 −8%。
2. **Nous 免费席缩至 1**：12/5 23:29 `stepfun/step-3.7-flash:free` 撤下，`:free` 2→1，现役仅 `upstage/solar-mini-4-5:free`；全网该模型免费渠道 2→1。
3. **Tinsel Alpha 四处零价**：OR / Zen / Vercel AI Gateway / Kilo Code 均可调、1M，12/6 0 时实测 28 tok/s、中位延迟 9.76s、3 天可用率 97.19%（较昨 100% 略降），Hermes Agent 已跑 110 亿 token。限制：大陆与 EU 区不可用、Vercel 须绑卡、免费期提示词可能被保留（不训练）。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 472 → 464 | 零价 16 / `:free` 12 持平 |
| OpenCode Zen | 110 持平 | 免费 12 持平 |
| Nous Portal | 413 → 404 | `:free` 2 → 1 |

- OR 撤 8 款全付费，零进账；现役 12 款 `:free` 全持平（Flint 1.1/Latest、Toolcall、Nemotron 四款、Gemma 4 两款、ERNIE-5.5-Flash、Particle-1、LFM3-1.7B），另 4 款零价无后缀（Tinsel Alpha、Lyria 3 Pro/Clip、Free Router）。
- Zen 零进出；文档页 Free 区仍列接口已撤的 tidepool（滞后）。
- Nous 撤 8 款付费 + step-3.7-flash:free；Tinsel Alpha 零价无 `:free` 后缀、不计席。

## 全网六进六出

- 在线免费模型 235 持平 / 端点 302 / 提供商 17。
- 新上：Gemini 2.5 Flash（UnoRouter 独家 AA 13.1）、Mn Violet Lotus 12B、K Exaone 2.5（回炉）、Pplx Decider V1.3（英伟达 Build）、L3 8B Stheno V3.2、Tinsel Alpha（OR+Zen）。
- 下架：Qwen 3.8 Flash Next（原前十 AA 39.8）、Gemini 3.5 Flash / 2.5 Flash Lite（一日游）、Muse Glimmer 30B、SenseNova 6.8 Flash、Grok Imagine Image。GLM-5.3-Flash 免费渠道 4→3（丢 Openference）。
- 免费榜首：Grok 4.7 AA 46.4 > GLM 5.3 44.8 > Step 5 Preview 43.7 > GLM 5.3 Flash 41.8 > Gemini 3.8 Flash 40.9。

## 新羊毛

- WorkBuddy：DeepSeek V4.1 Flash 国际版客户端 0 倍率限免至 12/14（国内版无）
- ZCode：周末包 1 亿 GLM-5.4 明日 09:00 清零、名额基本领完；每日 3 亿 GLM-5.3-Flash 连 13 天未发放，下一轮 12/11
- AutoClaw：新一周福利迟到 6 天，新用户注册仍领 2 亿 tokens
- 七牛 conatus：实名每日 1 亿（至 12/31）；minekuai 每日 5000 万；讯飞 Loomy 每日 5000 积分；SCNet 新客 1000 万 + 每日 10 点 0.1 元抢 5000 万 DS V4.1 Flash

## 现役免费强模

- OR `stealth/tinsel-alpha`（1M、28 tok/s、零价，大陆/EU 不可用）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，zero-retention，客户端内用）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（1M）
- OR `scaledown/toolcall:free`（工具调用专精、1M、BFCL v3 93%）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 :free）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- 智谱 `glm-4.7-flash` / `glm-4.5-flash`（长期免费）
- 七牛 `qiniu/conatus-free`（1M/128K，实名每日 1 亿至 12/31）

## 其他

- freellm.net 517+ / 31 家 / 235 verified（12/6 更新，G4 Hydrogen 92 榜首）
- llmperks（12/5 23:29 UTC）：OR 16、Nous 免费 1、Zen 11、UnoRouter 98、NVIDIA Build 19
- 国内：讯飞 Spark Lite 永久 0 元、腾讯云 TokenHub 每模型 100 万/1 年、美团 LongCat 每日 5000 万
- 避坑：第三方聚合站普遍滞后或误标（本期 Zen 文档页仍列已撤 tidepool、部分聚合表仍列已下架 Step 3.7 Flash），一律回官方核

## 前瞻

12/7 ZCode 周末包清零 + 腾讯云 hy4-preview 下线 · 12/8 SWE-2.1 免费止 + Kimi 科研首批 · 12/9 无问码清零 · 12/14 WorkBuddy 限免止 · 12/15 Perplexity $0 止 + 星辰 Xing4.1 收口 · 12/31 七牛 conatus + Fish Audio + TokenHub + Zen Flash 5 折。
