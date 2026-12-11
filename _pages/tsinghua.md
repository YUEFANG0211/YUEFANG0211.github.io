---
title: "Tsinghua University"
permalink: /work/tsinghua
layout: work
excerpt: "Joint internship on incremental perception: zero-shot detection of new categories without catastrophic forgetting."
---

<p>清华大学车辆与运载学院智能出行所 · 北京 · 联合培养实习生 · 2024.05–11</p>

<p>这段实习做的是自动驾驶视觉感知的增量学习。路上会出现训练集里没有的新目标。模型要能靠少量新类别样本认出它们，同时不要把已经会的类别忘掉。</p>

<h2>增量感知</h2>
<p>整条链路分操作端、服务器和车端。我负责其中的感知增量模块。车端先处理图像里的复杂场景，识别目标，结果经服务器转到操作端。操作端把目标分割出来，再用元学习为新目标生成原型，原型回到车端，感知模型就能适应新增类别。</p>
<p>具体工作是把这条模块落到能部署的方案上。我调研了 Meta-YOLO、Meta-DETR、Meta R-CNN 等能做增量检测的方法，整理成技术报告，在实验室服务器上部署，并写了项目的模块划分和信息流说明。</p>

<h2>专利</h2>
<p>项目转化为专利《一种基于增量式学习的感知模型的目标检测方法及装置》，申请号 <a href="https://pss-system.cponline.cnipa.gov.cn/retrieveList?prevPageTit=changgui" target="_blank" rel="noopener noreferrer">CN202411715425</a>。</p>

<p><a href="/">返回主页</a></p>
