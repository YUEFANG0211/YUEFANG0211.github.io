---
title: "COOWA"
permalink: /work/coowa
layout: work
excerpt: "Data algorithms internship: a closed-loop driving-behavior data harness, and world-model simulation data."
---

<p>酷哇科技 · 上海 · 自动驾驶算法 · 数据算法实习生 · 2026.05–07</p>

<p>在酷哇做的是驾驶行为数据。模型要同时判断自车行为和他车交互，数据不能一次配死。我参与两块：用 data harness 搭一条能按训练结果调整数据的闭环，以及用世界模型合成仿真数据。</p>

<h2>数据飞轮</h2>
<p>任务是多类驾驶行为分类。输入是若干帧里自车和他车的运动，输出是编码后的自车行为和交互行为。同一时刻可以同时出现多种行为，行为按组编码，同一组里只发生一种。</p>
<p>数据选取是多轮的。每一轮取数、核对、训练、校验，再决定下一批数据怎么补、怎么筛、怎么混：表现差的行为提高占比，同时留一部分通用数据。历史轮次的策略和反馈会留下来，方便复核。部分任务准确率到 80%。</p>

<figure>
  <img src="/images/coowa-engine.png" alt="One round of the data flywheel: retrieve labels, cross-check, train, validate, and keep or drop the recipe." />
  <figcaption>数据飞轮一轮的执行记录：取数、核对、训练、校验，再决定这一轮配方是否留下。</figcaption>
</figure>

<h2>红黑节点</h2>
<p>数据怎么扩、怎么交给训练，记成一棵搜索树。红节点负责找外部数据放进数据池，黑节点从数据池里挑样本交给训练并记下得分。树长出来之后，留下得分最高的那一条路径。</p>

<figure>
  <img src="/images/coowa-point.png" alt="A search tree of red and black nodes for driving-behavior data, with one best path marked." />
  <figcaption>红黑节点长成的搜索树。红节点取数据，黑节点交给训练，高亮的是当前得分最高的路径。</figcaption>
</figure>

<h2>世界模型</h2>
<p>另一块是仿真数据。探索用 Cosmos Drive Dreams 这类世界模型，根据已有驾驶场景生成新的仿真数据，用来补充训练和测试里缺少的情况。</p>

<p><a href="/">返回主页</a></p>
