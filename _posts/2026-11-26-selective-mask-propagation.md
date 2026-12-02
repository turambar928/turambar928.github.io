---
title: "Selective Mask Propagation for Multi-Object Tracking"
date: 2026-11-26
layout: paper-note-post
categories:
  - paper-notes
tags:
  - ai4sports
  - tracking
  - segmentation
  - player-identification
  - sportsmot
venue: "arXiv 2026"
---

**论文** [Selective Mask Propagation for Multi-Object Tracking](https://arxiv.org/abs/2606.13033)<br>
**作者** Alexander Holmberg<br>
**版本** 笔记参考 arXiv v3<br>
**代码** [selective-mask-propagation](https://github.com/holma91/selective-mask-propagation)

## 昂贵的分割模型应该在什么时候参与

轻量 tracker 可以处理很多普通帧，但多人交叉、贴近和遮挡时，几个候选匹配的代价可能非常接近。视频分割模型能够利用像素级信息保持目标，却有较高计算开销。文章尝试根据关联的不确定性，选择需要分割模型参与的短窗口。

## 用匹配间隔触发额外计算

基础跟踪器持续运行。系统观察匹配代价中最好和次好候选之间的间隔，间隔较小时打开一个窗口，让 VOS 模型从较可靠的历史状态传播 mask。

窗口结束时，只有当分割结果对原身份分配提出足够可信的纠正，才应用身份交换。这个门控规则也把风险集中到了错误接受一次身份交换的情况，便于单独分析。

## 体育结果还包含全局关联

论文使用 Deep-EIoU 和 SAM 3 实例化方法，并加入 Global Track Association，将出画后重新进入的轨迹通过号码、球队和外观信息关联起来。v3 报告这个完整配置在 SportsMOT 上达到 87.2 HOTA。

因此复现时需要保留完整配置名称，并区分选择性 mask 传播和全局轨迹关联分别带来的贡献。代码仓库提供了示例视频与计算开销测试入口。

## 我的想法

感觉“先估计哪里困难，再把计算花在那里”很适合体育视频。多数时间球员分得开，关键身份错误却可能集中在抢篮板和身体接触的几秒里。用这类困难窗口构造测试子集，可以更清楚地观察系统有没有解决核心问题。

评测也应该记录额外模型实际处理了多少帧、调用多少次，以及是否需要完整视频的后处理。尤其是全局轨迹关联可以利用后面的证据，若目标是实时系统，就需要另行限制可用时间范围。
