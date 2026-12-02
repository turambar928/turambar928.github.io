---
title: "BasketEvent: Understanding Who Did What and When in Basketball Videos"
date: 2026-11-24
layout: paper-note-post
categories:
  - paper-notes
tags:
  - ai4sports
  - basketball
  - benchmark
  - event-understanding
  - player-identification
  - temporal-grounding
venue: "BMVC 2026"
---

**论文** [BasketEvent: Understanding Who Did What and When in Basketball Videos](https://arxiv.org/abs/2607.21267)<br>
**作者** Yu Zhang, Jiayuan Rao, Haoning Wu, Weidi Xie<br>
**项目与数据入口** [BasketEvent](https://zhangyu2003.github.io/BasketEvent/)

## 事件怎样对应到具体球员

一段篮球视频里同时有投篮、助攻和篮板，只预测“这段发生了投篮”，丢掉的信息还很多。BasketEvent 把理解单位细化到球员与事件的对应关系，同时关注关键证据出现的时间。

数据来自 NBA 官方 play-by-play 和转播视频。作者从结构化字段提取投篮、罚球、犯规等事件，再通过描述文本补出助攻、盖帽、抢断和跳球。重叠的片段会合并，一个视频可以包含多个球员的多个事件。

## 数据和时间标注

数据覆盖 226 场比赛，共 34,931 段视频、51,663 个球员级事件样本，包含 10 类事件。训练和测试按比赛划分，测试集来自 37 场未见过的比赛。

精确时间区间单独标在测试子集上，每类事件抽取 100 个球员级样本，共 1,000 个。使用时需要区分大规模球员事件标签和这个时间定位子集，两者提供的监督粒度不同。

## PlayNet 怎样利用球员和球的关系

PlayNet 先获取球员和球的轨迹，把目标球员的局部视觉特征、全局球场信息及其他实体放在一起建模。球员之间的关系、球员与球的接触，以及前后帧中的变化，都参与事件判断。最后用门控聚合突出少量关键时间片段。

论文比较了整段视频识别、球员 crop 识别和交互建模。结果支持在目标球员周围建模交互，评测也分别检查事件识别和时间证据定位。

## 我的想法

这篇和最近做的体育 benchmark 很贴近。一次进攻里的“投篮者”“助攻者”“抢篮板者”是不同角色，标签最好能明确绑定到参与者。只检查事件词是否出现，很容易把球员关联错误漏掉。

按比赛划分也值得参考。同一场比赛的转播包装、阵容和相邻事件高度相似，随机切片会让泛化结果变得难解释。另外，官方事件记录中的时间和画面里的决定性瞬间可能有偏差，做时间评测时仍然需要人工核对具体证据区间。
