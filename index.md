---
layout: default
title: "模型上架：glm-5.4"
description: "2026 年 12 月 3 日 00:32（Asia/Shanghai），第三方接口聚合站 tryallapi / momoAPIPro（tryallapi.com）在系统公告里写了一条："
---

# 模型上架：glm-5.4

2026 年 12 月 3 日 00:32（Asia/Shanghai），第三方接口聚合站 tryallapi / momoAPIPro（[tryallapi.com](https://tryallapi.com/)）在系统公告里写了一条：

> 模型上架：glm-5.4

![tryallapi 系统公告：模型上架 glm-5.4](https://upload.maynor1024.live/file/1796256044645_01-system-announcement-glm-5.4.png)

> 图注：2026-12-03 站点系统公告截图。与本文直接相关的是右侧「模型上架：glm-5.4」这一条；同屏还有其他模型下架或维护通知，均与本文无关。

要在自己的项目或脚本里按量调用，可以从这个注册入口进入：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

本文按 **2026 年 12 月 3 日（Asia/Shanghai，UTC+8）** 对系统公告、公开定价目录、站点文档，以及智谱官方资料的复核来写。先把几件事说清楚：

- tryallapi.com / momoAPIPro 是**第三方 API 聚合站**，不是智谱（Zhipu / Z.ai / [bigmodel.cn](https://docs.bigmodel.cn/cn/guide/models/glm-5.4)）官方，也不是官方 GLM API。
- 官方能力、定价和条款，以智谱公布的内容为准。tryallapi 上的是否在线、开放分组和价格，是站点自己的安排，之后可能调整，请以当天控制台、模型广场和文档为准。
- 下面关于架构、上下文长度、多模态和推荐参数的说明，均转述**官方资料 / 官方称**，不是本文或 tryallapi 的实测结论。
- 官方文档里的参数名、默认值和模态，不自动等于这条聚合通道已经开放的能力。尤其是视频、文件等输入，除非站点当天明确支持，否则不要默认可以按官方文档原样传入。

## 官方资料里的 GLM-5.4

按智谱文档《[GLM-5.4](https://docs.bigmodel.cn/cn/guide/models/glm-5.4)》和[发布记录](https://docs.bigmodel.cn/cn/update/new-releases)，官方模型编码是 `glm-5.4`。产品在 **2026 年 11 月 23 日**发布，官方 API 在 **2026 年 12 月 2 日**上线。英文说明也可见 [Z.ai 的介绍](https://z.ai/blog/glm-5.4) 和 [docs.z.ai 的 GLM-5.4 页](https://docs.z.ai/guides/llm/glm-5.4)。

官方称，这是智谱首款采用 Loop Transformer 架构的旗舰模型：把 GLM-5 基座中的 28 层循环执行两轮，在参数量不变的情况下做更深的推理，并称由此把智能水平提升到接近 2–3T 级模型。官方把编程延伸到视频制作、游戏开发、3D 建模和机械设计这一方向，称作「泛 Coding」。这些都是官方表述，本文没有做效果评测。

官方文档列出的模态和长度是：输入为视频、图像、文本、文件，输出为文本，上下文 1M，最大输出 128K。官方还写明支持工具调用、思考模式、流式输出和视觉理解。推荐设置是 `temperature=1`、`top_p=0.95`、`reasoning_effort=max`；`thinking.type` 仅支持 `enabled`。发布记录还写明：在官方**标准 API** 上，保留式思考默认开启，`thinking.clear_thinking` 默认为 `false`。

官方 API 支持 OpenAI Chat Completions、OpenAI Responses，以及 Anthropic Messages。这只说明智谱官方接口的协议范围，不代表 tryallapi 已经开放了同样的全部接点。

## 定价目录里怎么写

截至 2026 年 12 月 3 日，公开定价目录（`/api/pricing`）里**已经有** `glm-5.4` 这一条，状态为可用。目录里该记录的创建时间是 2026-12-02 18:11（Asia/Shanghai），系统公告则是 12 月 3 日 00:32 发出。供应商显示为 ChatGLM。站内标签是「对话、工具、识图」，`show_image_upload` 为 1，模型类型为「对话」。

目录里的中文描述原文是：

> GLM-5.4 是智谱的旗舰大模型，采用 Loop Transformer 架构，能用更少的参数做更深的推理，智能水平对标 2–3T 级模型。它自带视觉理解、支持 100 万 token 上下文，擅长把"编程"延伸到视频、游戏、3D 建模等创作场景，也就是智谱说的"泛 Coding"。

需要分开看的有两点：

- 描述写了「支持 100 万 token 上下文」，但当天这条模型的标签里**没有**出现「1M」。相比之下，同目录里的 `glm-5.3`、`glm-5.3-flash` 标签带有「1M」。实际上下文上限请以当天模型广场和控制台返回为准，不要只按官方 1M / 128K，或只按这段描述来假设。
- 标签有「识图」，目录也打开了图片上传标记。这只能说明站点把图像输入写进了这条模型的展示信息。官方文档还写了视频和文件输入，但当天目录和标签没有单独标明这两项；**不要默认 tryallapi 已经开放官方全部模态**。

同目录里还有 `glm-5.3`、`glm-5.3-flash` 等既有条目。调用时请把 `model` 写成 `glm-5.4`，不要和旧 ID 混用。

截至复核时，[docs.tryallapi.com](https://docs.tryallapi.com/) 的文档索引和站点地图里，**没有**单独的 `glm-5.4` 说明页。一般调用可参考站点的 OpenAI 兼容接口文档：[对话补全](https://docs.tryallapi.com/reference/v1/chat/completions)。

## 怎么调用

定价目录给 `glm-5.4` 标注的接点类型是 `openai` 和 `anthropic`，对应：

1. OpenAI 兼容：`POST /v1/chat/completions`
2. Anthropic Messages：`POST /v1/messages`

官方还支持 OpenAI Responses，但当天目录给这条模型列出的接点**没有** `openai-response`。若要用 Responses，请先在控制台或模型广场确认，不要默认已经开通。

文档站点有时仍会把示例 Host 写成 `https://api.maynorai.asia`。先前已有说明这条备用线路可能无法稳定访问，**不要作为首选**。实际请求请用控制台或文档说明里的可用地址，例如 `https://tryallapi.com` 或国内节点 `https://api.tryallapi.com`。现网常见的 OpenAI 兼容 Base URL 写法是在站点根地址后加 `/v1`，具体以当天页面为准。

调用时把 `model` 填成 `glm-5.4`。按 OpenAI 兼容格式，最简请求可以是：

```json
{
  "model": "glm-5.4",
  "messages": [
    {
      "role": "user",
      "content": "你好，请介绍一下自己。"
    }
  ]
}
```

官方推荐的 `temperature`、`top_p`、`reasoning_effort` 和思考相关字段，是智谱官方接口的建议；这条聚合通道是否接受同名参数、默认值是否相同，请用小流量先试，不要直接假定与官方标准 API 完全一致。

## 价格和分组

截至 2026 年 12 月 3 日，公开定价目录里：

- `glm-5.4` 的计费类型是按量（目录字段 `quota_type` 为 0，按 token，不是按次），`model_price` 为 0，采用倍率计价。
- 目录给出的模型倍率是 `model_ratio` 为 0.7，`completion_ratio` 约为 3.142857，`cache_ratio` 约为 0.185714。当天这条记录没有单独给出 5 分钟或 1 小时缓存创建倍率。
- 可用分组是 **Self-Deployed-1**（分组倍率约 0.66）、**Self-Deployed-2**（约 1.1）、**Self-Deployed-3**（约 1.65）。这些是 tryallapi 的分组名，不是智谱官方的产品线。
- 同目录里的 `glm-5.3` 除了上述 Self-Deployed 分组，还列出了 Alibaba-3 和 glm-1。`glm-5.4` 当天**没有**出现在这两个分组里，不要按 5.3 的分组去选令牌。

公开目录只提供了倍率，没有直接写出「每百万 token 多少钱」。模型广场页面上如果展示了分组单价，请打开当天的 `glm-5.4` 详情核对。本文不把倍率换算成单价。实际扣费以控制台账单和当时命中的分组为准。

上架不等于每个分组一直可用，也不承诺上下文长度、模态支持、成功率或生成质量。

## 快速上手

1. 通过 [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) 注册并登录控制台。
2. 新建令牌时，确认分组能用到 **Self-Deployed-1 / Self-Deployed-2 / Self-Deployed-3**（以当天控制台为准）。
3. 调用时 `model` 填写 `glm-5.4`，不要写成 `glm-5.3` 或其他旧 ID。
4. 可走 `POST /v1/chat/completions`，或按目录提供的 Anthropic 接点走 `POST /v1/messages`。
5. 先小流量试调用和识图等能力，对照消费记录里的实际扣费，再决定要不要批量使用。

## 需要记住的几点

- tryallapi / momoAPIPro 是第三方按量通道，不是智谱、Z.ai 或 bigmodel.cn 的官方服务。
- 系统公告原文是「模型上架：glm-5.4」，发布时间是 2026 年 12 月 3 日 00:32（Asia/Shanghai）。
- Loop Transformer、「泛 Coding」、1M 上下文和 128K 最大输出等，是官方资料中的说法；tryallapi 是否完整提供这些能力，要以当天控制台和模型广场为准。
- 公开定价目录里已有 `glm-5.4`，按 token 计费，分组为 Self-Deployed-1 / 2 / 3；目录只给出倍率，本文不换算单价。
- 价格、分组和可用性都会变，请以 2026 年 12 月 3 日之后的当天页面为准。
