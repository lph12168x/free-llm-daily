# 免费大模型日报 · 2026-12-03

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **GLM-5.4 首发双池，首个 Loop Transformer 旗舰**：智谱在 750B 规模上把 GLM-5 基座 28 层循环两次，官方称智能比肩 2–3T 参数模型；1M 上下文 / 128K 输出、原生图像/视频/文件输入、保留式思考默认开、闲时最高 200 tok/s。$1.40/$4.40（缓存 $0.26）与 GLM-5.3 同价、付费非免费；OR + Nous 上架。
2. **Flint 1.1 开源登 OR 免费池**：Recursive 编码模型 39.8B/约 2.5B 激活 MoE、Apache 2.0、262K，6 种 agent 框架解决率 81.6%→92.0%、无效工具调用 ≤0.4%，TTFT 0.8s / 65 tok/s；OR + UnoRouter 免费，替换 flint-v1.0。
3. **OR 新增 <code>:tee</code> 加密推理端点**：请求加密到 provider 飞地内密钥，回应 11 月提示词泄露事件（下线 3 家 provider、移除 125 个端点 ZDR 资格）。须 `provider.tee=true` 才走加密路径；非免费标识。
4. **Gemini 4 Live / Live Translate 发布**：实时语音与 70+ 语种同传，首音 0.39s、Tau Voice v2 79.6%；Live Translate 在 AI Studio / Gemini Live API 有免费档。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 468 → 468（+flint-v1.1:free / ~flint-latest:free / particle-1:free 回归 / glm-5.4 + 4 款 :tee，−flint-v1.0:free / step-5-preview / solar-mini4 / kimi-k2-0905） | 零价 13 → 15 / `:free` 10 → 12 |
| OpenCode Zen | 108 持平 | 10 款（须客户端内用） |
| Nous Portal | 409 → 412（+glm-5.4 / ergo:US / :tee，−solar-mini4 / step-5-preview） | `:free` 2 → 1（仅 step-3.7-flash:free） |

OR 现役 12 款 `:free`：Flint 1.1 / Toolcall / Nemotron 3 Ultra、3.5 Lightning、3.5 Super VL、3 Nano Omni、Gemma 4 31B/26B-A4B、ERNIE-5.5-Flash、Particle-1、LFM3-1.7B、Flint Latest；另 3 款零价无后缀。价格线 11 笔涨多跌少：`~glm-latest` 输入 +1619%（疑路由）、`v4-flash-0731` +185%、`v4-pro-0813` +123%；反向 `mimo-v2.6-flash-mopd` 双降 50%、`kimi-k2.5` 双降 17%、`muse-glimmer-30b` −17%。

## 现役免费强模

- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，zero-retention，客户端内用）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（AA 22.9 / 1M）
- OR `scaledown/toolcall:free`（工具调用专精、1M、BFCL v3 93%）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- 智谱 `glm-4.7-flash`（200K、输入/输出/缓存全免、长期免费）
- 七牛 `qiniu/conatus-free`（1M/128K，实名每日 1 亿至 12/31）

## 其他

- freellm.net 516+ / 31 家 / 234 verified（12/2 更新）
- Runcrate：GitHub 账号满 30 天免费 DS V4.1 Flash / GLM-5.3 / Qwen3.8 Flash（每周额度）
- Experiential Labs：DS V4.1 Flash / GPT-6 Luna / Jev 零 token 费（有 hourly/daily caps）
- Command Code MOAT 会员免费无限量 + 70% 批发折扣
- 商汤 SenseNova 公测全免；天翼星辰 10 亿 Token 领券至 12/15；硅基流动 Xing4.1 至 12/15

## 前瞻

12/4 SWE-2 Flash 免费截止 · 12/7 火山 glm-5.4 到期 · 12/8 Kimi 科研首批 · 12/10 谷歌智能眼镜首发 · 12/15 天翼停券 + 星辰 Xing4.1 收口 · 12/31 七牛 conatus + Zen Flash 5 折 + TokenHub。
