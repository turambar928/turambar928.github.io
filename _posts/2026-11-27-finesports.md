---
title: "FineSports: A Multi-person Hierarchical Sports Video Dataset for Fine-grained Action Understanding"
date: 2026-11-27
layout: paper-note-post
categories:
  - paper-notes
tags:
  - ai4sports
  - basketball
  - benchmark
  - action-localization
  - fine-grained-actions
venue: "CVPR 2024"
---

**论文** [FineSports](https://openaccess.thecvf.com/content/CVPR2024/html/Xu_FineSports_A_Multi-person_Hierarchical_Sports_Video_Dataset_for_Fine-grained_Action_CVPR_2024_paper.html)<br>
**作者** Jinglin Xu, Guohao Zhao, Sibo Yin, Wenhao Zhou, Yuxin Peng<br>
**数据与代码入口** [FineSports](https://github.com/PKU-ICST-MIPL/FineSports_CVPR2024)

## 一次篮球动作还能拆多细

一次进攻可以包含运球、突破、挡拆和出手，不同球员的动作又相互影响。FineSports 用层级标签描述这些过程，并把目标动作标到对应球员的空间和时间位置。

## 语义层级和时空标注

数据包含 10,000 段 NBA 视频、12 类较粗动作、52 类细粒度子动作，约 16,000 个动作实例和 123,000 个时空 bounding box。

粗粒度动作可以继续分解成具体步骤，例如突破方向、挡拆配合和不同形式的投篮。标注同时记录相关球员的位置，以及子动作的开始和结束，让动作类型与画面中的行动过程对应起来。

## PoSTAL 怎样定位目标动作

作者提出 Prompt-driven Spatial-Temporal Action Localization，利用描述目标的文本提示引导动作编码，再预测对应的 action tube 和细粒度动作。评价因此需要同时检查动作类别、空间框和时间区间。

数据的目标是细粒度动作理解，使用时可以从官方仓库进入代码和数据流程，并确认数据发布的申请或使用条件。

## 我的想法

感觉这篇适合参考动作词表怎么设计。若一个 benchmark 只有“投篮”和“传球”这类粗标签，很难观察模型是否识别了更细的动作过程。但标签细化之后，标注者对动作边界和类别差异的共识会更重要。

我也会把动作 tube 和真实球员身份分别看待。知道画面里哪一个框在做动作，有助于定位参与者，继续对应到号码或姓名时还需要身份信息。若把动作标注和身份标注接起来，可以形成更完整的“谁在什么时候做了什么”的评测。
