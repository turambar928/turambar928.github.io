---
title: "Player-Centric Multimodal Prompt Generation for Large Language Model Based Identity-Aware Basketball Video Captioning"
date: 2026-11-24
layout: paper-note-post
categories:
  - paper-notes
tags:
  - ai4sports
  - basketball
  - player-identification
  - benchmark
  - commentary-generation
venue: "ICCV 2025"
---

**论文** [Player-Centric Multimodal Prompt Generation for Large Language Model Based Identity-Aware Basketball Video Captioning](https://arxiv.org/abs/2507.20163)<br>
**作者** Zeyu Xi, Haoying Sun, Yaofei Wu, Junchi Yan 等<br>
**代码与数据入口** [LLM-IAVC](https://github.com/Zeyu1226-mt/LLM-IAVC)

## 解说中的名字从哪里来

体育视频描述经常能说出动作，却叫不对球员。即使额外提供球员名单，模型也可能把名单里的名字和画面里执行动作的人配错。LLM-IAVC 尝试从球员自身的视觉序列中提取身份信息，再把身份与动作内容连接起来。

## 球员提示怎样形成

方法先用 Player Identification Network 对球员序列编码，预测身份并提取视觉特征。训练时使用整理好的球员片段，推理时通过跟踪器获得球员序列，再选择置信度较高的候选。

Bidirectional Semantic Interaction Module 让球员信息与视频内容相互更新，Visual Context Learning Module 提取关键场景上下文。它们共同形成交给 LLM 的多模态提示，最终生成包含球员名字的解说。

## NBA-Identity 和评测

作者构建 NBA-Identity，包含 9,726 段视频、9 类主要事件，并在该数据和 VC-NBA-2022 上比较生成效果。这里的重点是让名字有对应的视觉依据，同时维持动作描述的完整性。

官方仓库提供代码和视频特征入口。整理可复现资源时，特征、球员序列、原视频和标注需要逐项确认，因为不同输入支持的实验范围不同。

## 我的想法

这篇让我更在意“球员识别”这个词的具体含义。识别某个已知名字、读出号码、保持轨迹一致，以及判断谁执行了动作，分别需要不同的标签。做体育 benchmark 时，应该明确模型被提供了哪些候选身份信息。

解说评测也需要额外检查身份和动作的绑定。两句话可能只差一个球员名字，语言指标却仍然接近。可以把执行者、动作、结果拆出来统计，再检查这些字段是否对应同一个事件。这样更容易定位系统到底在哪一步失败。
