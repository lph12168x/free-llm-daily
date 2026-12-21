# 免费大模型日报 · 2026-12-21

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日值得看

- **INTELLECT-4 免费空降 OR**：Prime Intellect 12/19 发布并 MIT 开源，284B 总参 / 13B 激活 MoE，基于 DeepSeek-V4-Flash-Base 后训练，原生递归语言模型（持久内核写 Python、自我压缩上下文、委派子智能体），1.05M 上下文 / 131K 输出，支持工具调用与结构化输出。免费档 `prime-intellect/intellect-4:free` 零价，另有付费版 $0.10/$0.40；官方多基准均分 54.3%、Terminal-Bench 2.1 81.0。免费档记录执行轨迹用于训练 4.1，自部署缺 Jinja 模板需 vLLM nightly。
- **Gemini Helium GA，免费层可用**：Google 12/18 发布 Helium（Hydrogen 继任者），1M 上下文、五档思考（minimal~xhigh）、64K 默认请求、文/图/音/PDF/视频全模态。官方 changelog 明示 AI Studio 与 API 的 free / paid 两档均可用，付费 $1.50/$7.50 持平；默认推理得分追平 Hydrogen 最高档、输出 token 减 40%+。OR / Zen / Nous 同日上架付费档，freellm.net 榜首 94 分。

## 三池清点

| 通道 | 总量变化 | 免费席 |
|---|---|---|
| OpenRouter | 472 → 480 | 零价 17 → 18 / `:free` 13 → 14 |
| OpenCode Zen | 132 → 144 | 免费席 11 持平 |
| Nous Portal | 415 → 422 | `:free` 1 持平 |

- OR 唯一免费新增 INTELLECT-4:free；午间仅新增付费 `inkling-2-small:tee`，免费席零进出。现役 14 款 `:free`：INTELLECT-4 / GLM 5.3 / Flint 1.1 / Nemotron 四款 / Gemma 4 两款 / Toolcall / Toolcall Fast / LFM3-1.7B / 两个 latest 别名。50 次/天，充值 $10 后 1000 次/天。午间 DS v4-pro-0813 输入/输出均减半，V4.1 Flash 1214 输出降约 42%。
- Zen 新增 12 款全付费，无退场；免费席仍 DeepSeek V4.1 Flash、Flint 1.1、Hy4 Flash、MiMo、Nemotron Lightning / Super VL、Big Pickle 等，仅客户端内可用。
- Nous 新增 gemini-helium / intellect-4 / muse-glimmer-1.5 等全付费；免费仍仅 `upstage/solar-mini-4-5:free`。

## 其他免费渠道

- **Kilo Gateway**：12 款免费，含 INTELLECT-4、Nemotron 3 Ultra / 3.5 Super VL / Lightning、Flint 1.1、Toolcall / Fast、Glyph Cluster；支持匿名调用，**200 次/小时/IP**。免费路由可能记录或训练数据，勿发敏感内容。
- **UnoRouter**：116 个 `:free` 端点（含聊天/图/音/嵌入），代表为 GPT-6（1.1M）、DeepSeek V4.1 Flash、Gemini 3.6 Flash、GLM 5.3 Flash（均 1M）、Claude Haiku 5.5（20K）；**每账号每免费模型 1 次/分**。第三方中转、池子高频换血，敏感数据勿发。
- **Command Code 口径修正**：4 款零 token 价模型，但官方 Provider API 需 GOAT/Pro/Max 或按量 credits；Go 仅限 Command Code 客户端、无 API 权限。

## 免费额度

- Google AI Studio：Gemini Helium、Hydrogen、3.8/3.6 Flash 有免费层，数据可能用于改进产品。
- 七牛 Conatus Free：实名每日 1 亿 Token，单笔充值 >100 元升至 10 亿/日；12/31 23:59 止，不结转、不自动转付费。
- 智谱：GLM-4.7-Flash / 4.6V-Flash 长期免费；ZCode 新户 5 天共 4000 万 Token（客户端内）。
- 硅基流动：9B 及以下开源模型永久免费 + 实名 16 元券（认证活动至 12/31）；InferX：DS V4.1 Flash-1017 单价归零（512K，限时促销）。

## 第三方口径

- freellm.net：526+ / 31 家 / 246 verified（12/21 目录）；榜首 Gemini Helium 94、GLM 5.3 Free 90、G4 Hydrogen 90。
- 第三方目录可能滞后或误标，仅作发现线索，额度一律回官方核。

## 前瞻

12/21 千帆双十二收官、Arena GPT-6.3 Astra Medium 72h 免费试用止（北京 12/22 02:00）· **12/22 00:00 UTC Command Crux Alpha 免费止** · 12/24 GLM Coding Plan Flash 五折止、ZCode 体验档止 · 12/31 七牛 Conatus、星辰、Fish Audio、TokenHub、Zen Gemini Flash 折扣集中收口 · 2027/1/1 Gemini Flash 付费折扣结束翻倍（免费层不受影响）。

> 价格单位美元/百万 token；额度与截止日以官方实时页面为准。
