---
title: "Tsinghua University"
permalink: /work/tsinghua
excerpt: "Joint internship on incremental perception: zero-shot detection of new categories without catastrophic forgetting."
---
<style>
  .work-page p { text-align: justify; }
  .work-page h2 { margin-top: 1.6rem; }
  .work-page figure { margin: 1.2rem 0 1.4rem; text-align: center; }
  .work-page figcaption { color: #666; font-size: 0.95rem; margin-top: 0.45rem; }
  .work-page img { max-width: 100%; border-radius: 8px; box-shadow: 0 4px 16px rgba(0,0,0,0.12); }
</style>

<div class="work-page">

<p>清华大学车辆与运载学院智能出行所 · 北京 · 联合培养实习生 · 2024.05–11</p>

<p>这段实习做的是自动驾驶视觉感知的增量学习。路上会出现训练集里没有的新目标。模型要能靠少量新类别样本认出它们，同时不要把已经会的类别忘掉。</p>

<figure>
  <img src="/images/meta.png" alt="Street scene with detected cars, riders, and pedestrians." />
  <figcaption>车端感知要认出场景里的车、骑行者和行人，也包括后来新增的类别。</figcaption>
</figure>

<h2>增量感知</h2>
<p>整条链路分操作端、服务器和车端。我负责其中的感知增量模块。车端先处理图像里的复杂场景，识别目标，结果经服务器转到操作端。操作端把目标分割出来，再用元学习为新目标生成原型，原型回到车端，感知模型就能适应新增类别。</p>
<p>具体工作是把这条模块落到能部署的方案上。我调研了 Meta-YOLO、Meta-DETR、Meta R-CNN 等能做增量检测的方法，整理成技术报告，在实验室服务器上部署，并写了项目的模块划分和信息流说明。</p>

<h2>专利</h2>
<p>项目转化为专利《一种基于增量式学习的感知模型的目标检测方法及装置》，申请号 <a href="https://pss-system.cponline.cnipa.gov.cn/retrieveList?prevPageTit=changgui" target="_blank" rel="noopener noreferrer">CN202411715425</a>。</p>

<p><a href="/">返回主页</a></p>

</div>
