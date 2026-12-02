---
title: "DeepSport: A Multimodal Large Language Model for Comprehensive Sports Video Reasoning via Agentic Reinforcement Learning"
date: 2026-11-26
layout: paper-note-post
categories:
  - paper-notes
tags:
  - ai4sports
  - agents
  - reinforcement-learning
  - video-reasoning
  - benchmark
venue: "arXiv 2025"
---

**论文** [DeepSport](https://arxiv.org/abs/2511.12908)<br>
**作者** Junbo Zou, Haotian Xia, Zhen Ye 等<br>
**版本** 首发于 2025 年，笔记参考 2026 年修订版

## 让模型主动回看视频

体育事件的关键证据可能只出现几帧。固定均匀采样有时会漏掉接触、出手或犯规细节。DeepSport 让模型在推理中主动选择时间窗口，获取新帧，再根据新证据继续回答。

每轮模型可以调用取帧工具，也可以输出最终答案。视频观察和语言推理交替进行，形成多轮轨迹。

## 数据整理和两阶段训练

作者汇集 SPORTU、SportR、Sports-QA 等体育数据，将不同任务转成统一 QA 形式，覆盖 12 种运动。再用教师模型生成带工具调用的轨迹，检查答案、推理一致性和工具使用必要性，构建约 78k 的训练数据。

训练先进行课程式 SFT，再用 GRPO 做 agentic RL。奖励同时考虑答案、工具调用行为和格式，鼓励在确实需要新证据时回看视频，也约束重复探索。

## 怎样比较主动看视频的收益

论文用约 6.7k 的评测集合比较多任务、多运动表现，并报告使用的帧数。它还按视频划分问题，专门处理不同来源数据之间可能重叠的视频。

主动取帧的收益与初始采样、总帧预算、调用轮数和模型训练都有关系，分析时需要把这些条件对应到具体实验配置。

## 我的想法

最近整理 benchmark 后，感觉数据来源重叠是一个需要提前处理的问题。把几个公开集拼在一起，可能会把同一比赛片段的不同标注放进训练和测试。统一到原始视频或比赛层面去重，会比最后按题目随机分割更可靠。

主动取帧也可以成为一项独立能力来评价。除了最终答对多少，还能记录模型选了哪些时刻、新观察是否覆盖标注证据，以及增加了多少耗时。这样可以检查工具调用是否真的帮助获取了缺失信息。
