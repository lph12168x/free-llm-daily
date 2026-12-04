# 免费大模型日报 · 2026-12-04

> 13:10 快照 · 数据来自官方接口与官方页面 · 免费池日内会波动

## 今日头条

1. **MiniMax M4 落地 OR，登顶开放模型榜首（付费非免费）**：2.74 万亿总参 / 660 亿激活、1M 上下文、原生多模态 MoE；Arena 的 Agent Arena Index 1194 分登顶开放模型榜首（较 Hy4 高 27 分、成本低 15%；较 Kimi K3.1 Pro 高 48 分、成本低 73%），30 项评测 27 项开源第一、Coding 11 项 10 项第一。MSA2 稀疏注意力 + MFlashKV、昇腾 950DT 单芯 1589 tok/s。$0.80/$3.10（缓存 $0.05）付费非免费，权重「即将开放」、许可未标。
2. **SWE-2 Flash 免费今晚关闸**：免费期 12/4 18:00 UTC（北京 12/5 02:00）收官，之后 $0.10/$0.50；Free 档仅 Medium、仅 Devin Desktop / CLI（不含云端）。SWE-2.1 免费至 12/8。
3. **Nous 免费池回补，OR 零进出**：Nous solar-mini4 以 `upstage/solar-mini-4-5:free` 换版回归，`:free` 1→2，+3 款 Cohere embedding、总量 412→415；OR 468 持平、零价 15 / `:free` 12 全持平（+minimax-m4、−deepseek-r1t2-chimera 均付费）。

## 三池清点

| 通道 | 变化 | 免费席 |
|---|---|---|
| OpenRouter | 468 持平（+minimax-m4，−deepseek-r1t2-chimera 均付费） | 零价 15 / `:free` 12（全持平） |
| OpenCode Zen | 108 持平 | 10 款（须客户端内用） |
| Nous Portal | 412 → 415（+solar-mini-4-5:free + 3 款 Cohere embedding，−ripple-65b-preview） | `:free` 1 → 2（step-3.7-flash / solar-mini-4-5） |

OR 现役 12 款 `:free`：Flint 1.1 / Toolcall / Nemotron 3 Ultra、3.5 Lightning、3.5 Super VL、3 Nano Omni、Gemma 4 31B/26B-A4B、ERNIE-5.5-Flash、Particle-1、LFM3-1.7B、Flint Latest；另 3 款零价无后缀。价格线 10 笔涨多跌少：`ling-3.1-flash` 双涨 +300%、`ripple-65b` +100%、`sakana-namazu` +100%/+50%；反向 `v4-flash-0731` 输入 −65%（输出 +17%）。

## 现役免费强模

- OR `recursive/flint-v1.1:free`（39.8B/2.5B 激活、262K、solve 92%）
- Zen `deepseek-v4.1-flash-free`（AA 39.5，zero-retention，客户端内用）
- OR `nvidia/nemotron-3-ultra-550b-a55b:free`（AA 22.9 / 1M）
- OR `scaledown/toolcall:free`（工具调用专精、1M、BFCL v3 93%）
- Nous `upstage/solar-mini-4-5:free`（今日回归）
- G4 Hydrogen（Google AI Studio Free Tier 全免，freellm.net 92 榜首）
- 智谱 `glm-4.7-flash`（200K、输入/输出/缓存全免、长期免费）
- 七牛 `qiniu/conatus-free`（1M/128K，实名每日 1 亿至 12/31）

## 其他

- freellm.net 519+ / 31 家 / 237 verified（12/3 更新）
- llmlatency（12/4）：42 家 API 中 7 家永久免费层，OR TTFB 64ms 最快
- 第三方路由：OrcaRouter 13 款 / Openference 3 款（须 stream:true、50 RPM）/ UnoRouter 112 款 / Command Code MOAT 免费无限量 + 70% 折扣
- 多源实测：Zen 最稳（P50 2.9s）、OrcaRouter 卡资格、UnoRouter 限 1 请求/分
- 商汤 SenseNova 公测全免；天翼星辰 10 亿领券至 12/15；硅基流动 Xing4.1 至 12/15；讯飞 Spark Lite 永久 0 元

## 前瞻

12/7 火山 glm-5.4 到期 + Hy4 preview 下线 · 12/8 SWE-2.1 免费止 · 12/10 谷歌智能眼镜首发 · 12/15 天翼停券 + 星辰 Xing4.1 收口 · 12/31 七牛 conatus + Zen Flash 5 折 + TokenHub。
