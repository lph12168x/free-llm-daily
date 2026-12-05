# 免费大模型日报 · 2026-12-05

> 13:11 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **Tinsel Alpha 隐身零价双池空降**：12/4 上架，今日同日进 OR（`stealth/tinsel-alpha`）与 Zen（`tinsel-alpha-free`），输入/输出全零价、1M 上下文 / 94.4 万输出。面向高并发编码与工具调用的小模型，支持文/图/音/视频/文件输入。OR 实测 P50 3.29s / 34 tok/s、3 天可用率 100%。隐私：Zen 保留 30 天不训练，OR 提示可能被提供方保留、不支持欧盟区域内路由，反馈期随时可能收口。
2. **SubQ Savant 1.4 免费登 Zen（4M 上下文）**：`subq-savant-1.4-free` 单次可读 4,194,304 token，支持工具调用、结构化输出、图片/PDF 输入，独立每日请求上限、不用于训练（请求保留供滥用审查）。官方站另给前 1 万名注册用户 $15 额度（原价 $0.10/$0.50）。
3. **Qwen4-35B-A3B 开源**：Apache 2.0、35B 总参/3B 激活、1M、原生多模态，量化后单卡可跑，12 项基准 10 项超 Qwen3.8-27B。OR/Nous 上架价 $0.06/$0.36 属付费，免费路径是权重自部署。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 468 → 472，零价 15 → 16 | `:free` 12 持平 |
| OpenCode Zen | 108 → 110 | 免费 10 → 12 |
| Nous Portal | 415 → 413 | `:free` 2 持平 |

- OR 新增 +Tinsel Alpha（零价）+ Claude Mythos 5/5.1/5.2、GPT-5.6 Cyber、Qwen4-35B-A3B、R1T2 Chimera（付费），−3 旧付费模型；现役 12 款 `:free` 全持平，另 4 款零价无后缀。
- 价格线 13 笔涨跌互现：`gpt-oss-120b` 输入 +200%、`tencent/hy4` 翻倍、`kimi-k2.6` +46%；反向 `mythomax-l2-13b` −73%/−78%、`v4-pro-0813` 输入 −54%、`deepseek-v4-pro` 输入 −48%。
- Zen 新增 `tinsel-alpha-free` + `subq-savant-1.4-free`，无退场；文档页 Free 区仍列接口已撤的 tidepool（滞后）。
- Nous 新增 `tinsel-alpha` + `qwen4-35b-a3b`，−4 款旧版 DeepSeek；免费仍是 step-3.7-flash:free + solar-mini-4-5:free。

## 新羊毛

- Perplexity Orchestrator：DeepSeek V4.1 Flash 与 GLM-5.3 Flash $0 至 12/15（每组织每模型 100 万 token/分、500 万/时，须绑卡并充值 credits）
- Vercel AI Gateway：Fish Audio S3 Pro / Transcribe 2 Pro 免费至 12/31
- ScaleDown：新账户 5000 万 token、12 月免费免绑卡（分类/抽取/工具调用专用小模型）
- Kimi for Science：最高 ¥15 万 API 额度，首批 12/8 截止（申请评审制）
- ZCode 周末包：1 亿 GLM-5.4，12/4 23:00 开领、12/7 09:00 作废

## 现役免费强模

- OR `stealth/tinsel-alpha`（今日空降，1M、34 tok/s、零价）
- Zen `subq-savant-1.4-free`（今日空降，4M 上下文、独立每日限额）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，zero-retention，客户端内用）
- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（AA 22.9 / 1M）
- OR `scaledown/toolcall:free`（工具调用专精、1M、BFCL v3 93%）
- Nous `upstage/solar-mini-4-5:free`
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- 智谱 `glm-4.7-flash`（200K、输入/输出/缓存全免、长期免费）
- 七牛 `qiniu/conatus-free`（1M/128K，实名每日 1 亿至 12/31）

## 其他

- freellm.net 520+ / 31 家 / 238 verified（12/4 更新，G4 Hydrogen 92 榜首）
- llmperks 244 款免费模型 / 314 端点 / 17 家在线，27 款 7 日内新增
- llmlatency（12/5 04:44 UTC）：46 家 API，OR TTFB 96ms（速度指数第 2），商汤 SenseNova 1 起确认故障
- 国内：GLM-Z1-Flash 12/1 回归免费清单、讯飞 Spark Lite 永久 0 元、腾讯云 TokenHub 每模型 100 万/1 年、美团 LongCat 每日 5000 万
- 避坑：网传 $2.89 脚本换购 Google AI Ultra 非官方价，已有订阅被撤

## 前瞻

12/7 ZCode 周末包作废 + 火山 glm-5.4 到期 + Hy4 preview 下线 · 12/8 SWE-2.1 免费止 + Kimi 科研首批 · 12/9 无问码清零 · 12/10 腾讯云 DS-V4-Flash 下线 · 12/15 Perplexity $0 止 + 星辰 Xing4.1 收口 · 12/31 七牛 conatus + Fish Audio + TokenHub + Zen Flash 5 折。
