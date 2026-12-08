# 免费大模型日报 · 2026-12-08

> 13:18 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **OR 落地 5 款 `:tee` 加密推理端点，Nous 同步**：OpenRouter 464→470，新增 `gemma-4-26b-a4b-it:tee` / `qwen/qwen4-35b-a3b:tee` / `thinkingmachines/inkling-2-mini:tee` / `z-ai/glm-5.1:tee` / `z-ai/glm-5.2:tee`（请求加密至飞地内密钥、硬件隔离），另 +`gemini-3.1-flash-lite-image:batch` +`ling-3.2-flash` 付费、−`amazon/nova-premier-v1`；Nous 404→409 同步 5 款 `:tee`+ling-3.2-flash。背景：11 月提示词泄露后 OR 下线 3 家 provider、移除 125 端点 ZDR，12/1 上线 `provider.tee=true`，本期为具体端点首次批量落地（非免费但隐私价值高）。
2. **蚂蚁 Ling-3.2-flash 权重 MIT 开源**：12/08 00:58（北京）放出 `inclusionAI/Ling-3.2-flash`，560B 总参 / 25B 激活、原生多模态（文/图/视频）、1M 上下文，DeepSWE 72.1%（上代 59.7%）、AA v5 30→33，参考部署 8×141GB 或 4 卡 Blackwell；同日 OR+Nous 上架付费版 $0.30/$0.90（11/28 免费期已收），免费路径为权重自部署不计零成本池。
3. **今日关闸**：Cognition SWE-2.1 在 Devin Desktop/CLI 自助套餐免费至 12/8 太平洋时间（不含云端、Ultrafast 不参与），之后 $0.50/$2.50 每百万至 2027/1/30；Kimi for Science 最高 $20,000 API credits（约 70 亿 token）首批申请今日截止。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 464 → 470 | 零价 15 持平 / `:free` 11 持平 |
| OpenCode Zen | 110 → 111 | 免费 12 持平 |
| Nous Portal | 404 → 409 | `:free` 1 持平 |

- OR +5 款 `:tee` 加密推理端点 +`gemini-3.1-flash-lite-image:batch` +`ling-3.2-flash`（付费）−`amazon/nova-premier-v1`；现役 11 款 `:free` 不变（Flint 1.1/Latest、Toolcall、Nemotron 四款、Gemma 4 两款、Particle-1、LFM3-1.7B），另 4 款零价无后缀（Tinsel Alpha、Lyria 3 Pro/Clip、Free Router）。
- Zen +`amazon-ergo-1.0`（$1.10/$3.30）+`deepseek-v4.1-flash-ultra-fast`（$1.20/$4.80 临时）−`claude-sonnet-4-5`；免费 12 款零进出，须客户端内用。官方 Console 清单仍列接口已撤的 tidepool（滞后）。
- Nous +5 款 `:tee` +ling-3.2-flash −nova-premier-v1；Tinsel Alpha 零价无 `:free` 后缀、不计席。

## 价格线（10 笔）

- 降：`inkling-2-mini` 双降 59%（$0.06/$0.24→$0.0248/$0.099）、`gemma-4-26b-a4b-it` 输入 −34%/输出 −27%、`gemma-3-4b` 输出 −50%、`nemotron-3-ultra-550b` 输入 −50%、`qwen3.6-35b-a3b` 双降 7%。
- 升：`mimo-v2.6-flash-mopd` 与 `lingsante-3.1-air-vl` 各双涨 100%、`qwen3.6-27b` 输出 +22%、`glm-5.3-flash` 输入 +12%/输出 −4%。

## 新羊毛

- ZAI 桌面智能体 4.0.56（12/8 发版）：新用户登录 EOP 账号送 3 天 GLM-5.4 免费算力、1M 上下文、免填 Key，到期自动还原
- xAI Grok API：新户 $25 + 开启数据共享每月 $150
- 七牛 conatus：实名每日 1 亿至 12/31（单笔充值满 100 升 10 亿、缓存输入也计入、用完直接报错不转付费）
- GLM Coding Plan：7 天体验卡 2000 积分、GLM-5.3-Flash 消耗减半至 12/24；WorkBuddy DS V4.1 Flash 客户端限免至 12/14
- 智谱 8 款长期免费：GLM-4.7-Flash / GLM-4-Flash-250414 / GLM-Z1-Flash + 3 个 V 系 + CogView/CogVideoX-Flash（GLM-4.5-Flash 已下架）

## 现役免费强模

- OR `stealth/tinsel-alpha`（1M、零价，大陆/EU 不可用）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（1M）
- OR `scaledown/toolcall:free`（BFCL v3 93%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，客户端内用）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- Nous `upstage/solar-mini-4-5:free`（现役唯一 `:free`）

## 其他

- llmlatency（12/8 04:41 UTC）：46 家 API、7 家永久免费层（OR/Cohere/Novita/Groq/Z.AI/Gemini/SenseNova）、OR TTFB 97ms、Geometric 13ms 最快、Google/SambaNova 两起故障、nebius Token Factory 容量告警
- freellm.net 516+ / 31 家 / 234 verified（12/7 更新，G4 Hydrogen 92 榜首、NIM kimi-k3.1-pro 89）
- 避坑：Zen 文档页仍列接口已撤的 tidepool、buguoshixc 仍把智谱已下架的 GLM-4.5-Flash 标为免费、llmperks 仍按 12/7 口径——第三方普遍滞后，一律回官方核

## 前瞻

12/9 无问码清零 · 12/11 ZCode 下一轮周末包 · 12/14 WorkBuddy 限免止 · 12/15 Perplexity $0 止 + 星辰 Xing4.1 收口 · 12/24 GLM Coding Plan 减半止 · 12/31 七牛 conatus + Fish Audio + TokenHub + Zen Flash 5 折。
