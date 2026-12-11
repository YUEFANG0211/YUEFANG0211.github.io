---
title: "ByteDance Seed Robotics"
permalink: /work/bytedance
layout: work
excerpt: "Data algorithms internship: annotation pipeline, Physical VLM supervision, and data packaging for RUA and VLA."
---

<p>字节跳动 · 北京 · Seed Model Robotics · 数据算法实习生 · 2026.09–12</p>

<p>采集回来的机器人操作，一开始只是一段视频和一些物理信号，不同本体、不同采集方式的字段也不统一。我在这里做的是把这些原始记录变成下游训练和评测能直接使用的数据。工作分三块：多样性数据标注、Physical VLM 造数，以及面向 RUA 和 VLA 的数据入湖与打包。</p>

<h2>多样性数据标注</h2>
<p>一条 episode 要交出每个原子动作切片上的多字段标注，而不是把原始视频直接交给模型。字段包括主辅技能、主次物品、抓取点、起止位置、场景和工作面、工具属性，以及操作难度。每个字段单独迭代，再做质量管理。真机遥操、仿真和人类示教等来源，最后落到同一套 schema。这条产线已经有一版在线上运行。</p>

<figure>
  <img src="/images/seed-work1.png" alt="Robot video clips moving through slicing, field labeling, quality checks, and storage." />
  <figcaption>机器人操作视频的自动化标注：切片、字段标注、质检，再进入数据存储。</figcaption>
</figure>

<h2>Physical VLM 造数</h2>
<p>第二块是从轨迹里抽出空间和意图，做成 VLM 的监督数据。真机遥操、仿真轨迹和开源数据先整理成多轮对话：连续的执行阶段收成一个局部意图，几个意图再串成完成整段任务的过程。监督信号覆盖相机与桌面的空间关系、机器人自身的位置和姿态、从哪里接近和抓住、连续画面里的运动，以及动作有没有真正完成。</p>

<h2>数据入湖与打包</h2>
<p>第三块参与数据平台算子，面向 RUA 和 VLA 做多源数据的入湖、处理与打包。VLA 侧把同一批动作打成两种可训练的形态：一种是离散的动作 token，给自回归模型；一种是一段连续动作加上归一化统计，给流匹配模型。缺相机或无效时间步会在打包时标出来，训练时不计入。RUA 侧则服务机器人智能体要用的数据。</p>

<p><a href="/">返回主页</a></p>
