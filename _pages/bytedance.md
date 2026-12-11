---
title: "ByteDance Seed Robotics"
permalink: /work/bytedance
excerpt: "Data algorithms internship: annotation pipeline, Physical VLM supervision, and data packaging for RUA and VLA."
---
<style>
  .work-page p { text-align: justify; }
  .work-page h2 { margin-top: 1.6rem; }
  .work-page figure { margin: 1.2rem 0 1.4rem; text-align: center; }
  .work-page figcaption { color: #666; font-size: 0.95rem; margin-top: 0.45rem; }
  .work-page img { max-width: 100%; border-radius: 8px; box-shadow: 0 4px 16px rgba(0,0,0,0.12); }
  .work-page ul { margin-top: 0.4rem; }
</style>

<div class="work-page">

<p>字节跳动 · 北京 · Seed Model Robotics · 数据算法实习生 · 2026.09–12</p>

<p>采集回来的机器人操作，一开始只是一段视频和一些物理信号，不同本体、不同采集方式的字段也不统一。我在这里做的是把这些原始记录变成下游训练和评测能直接使用的数据。工作分三块：多样性数据标注、Physical VLM 造数，以及面向 RUA 和 VLA 的数据入湖与打包。</p>

<figure>
  <img src="/images/bytedance.png" alt="ByteDance Seed robotics data work: annotation, physical supervision, and data packaging." />
  <figcaption>机器人数据从原始视频，到可训练、可评测的结构化数据。</figcaption>
</figure>

<h2>多样性数据标注</h2>
<p>一条 episode 要交出每个原子动作切片上的多字段标注，而不是把原始视频直接交给模型。字段包括主辅技能、主次物品、抓取点、起止位置、场景和工作面、工具属性，以及操作难度。每个字段单独迭代，再做质量管理。真机遥操、仿真和人类示教等来源，最后落到同一套 schema。这条产线已经有一版在线上运行。</p>

<h2>Physical VLM 造数</h2>
<p>第二块是从轨迹里抽出空间和意图，做成 VLM 的监督数据。真机遥操、仿真轨迹和开源数据先整理成多轮对话：连续的执行阶段收成一个局部意图，几个意图再串成完成整段任务的过程。监督信号覆盖相机与桌面的空间关系、机器人自身的位置和姿态、从哪里接近和抓住、连续画面里的运动，以及动作有没有真正完成。这样模型学到的不只是认出物体，还有带尺度的空间判断和动作判断。</p>

<h2>数据入湖与打包</h2>
<p>第三块参与数据平台算子，面向 RUA 和 VLA 做多源数据的入湖、处理与打包。VLA 侧把同一批动作打成两种可训练的形态：一种是离散的动作 token，给自回归模型；一种是一段连续动作加上归一化统计，给流匹配模型。缺相机或无效时间步会在打包时标出来，训练时不计入。RUA 侧则服务机器人智能体要用的数据。</p>

<figure>
  <img src="/images/seed-robot-data.svg" alt="Three Seed robotics data tracks: field labels, physical VLM supervision, and a data platform for RUA and VLA." />
  <figcaption>三块工作：字段标注、物理与意图监督、入湖打包。</figcaption>
</figure>

<p><a href="/">返回主页</a></p>

</div>
