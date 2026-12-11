---
title: "COOWA"
permalink: /work/coowa
excerpt: "Data algorithms internship: a closed-loop driving-behavior data harness, and world-model simulation data."
---
<style>
  .work-page p { text-align: justify; }
  .work-page h2 { margin-top: 1.6rem; }
  .work-page figure { margin: 1.2rem 0 1.4rem; text-align: center; }
  .work-page figcaption { color: #666; font-size: 0.95rem; margin-top: 0.45rem; }
  .work-page img { max-width: 100%; border-radius: 8px; box-shadow: 0 4px 16px rgba(0,0,0,0.12); }
</style>

<div class="work-page">

<p>酷哇科技 · 上海 · 自动驾驶算法 · 数据算法实习生 · 2026.05–07</p>

<p>在酷哇做的是驾驶行为数据。模型要同时判断自车行为和他车交互，数据不能一次配死。我参与两块：用 data harness 搭一条能按训练结果调整数据的闭环，以及用世界模型合成仿真数据。</p>

<figure>
  <img src="/images/coowa-shixi.png" alt="Closed-loop driving-behavior data harness and world-model simulation at COOWA." />
  <figcaption>训练结果反馈到下一轮数据，世界模型用来补仿真场景。</figcaption>
</figure>

<h2>数据飞轮</h2>
<p>任务是多类驾驶行为分类。输入是若干帧里自车和他车的运动，输出是编码后的自车行为和交互行为。同一时刻可以同时出现多种行为，行为按组编码，同一组里只发生一种。</p>
<p>数据选取是多轮的。每一轮看模型哪里弱，再决定下一批数据怎么补、怎么筛、怎么混：表现差的行为提高占比，同时留一部分通用数据。历史轮次的策略和反馈会留下来，方便复核。部分任务准确率到 80%。日常的轨迹预测标注也走这条线：模型先出结果，规则和大模型再交叉核对。我负责把这条流程跑起来，并把分析结果反馈给对应模块。</p>

<h2>世界模型</h2>
<p>另一块是仿真数据。探索用 Cosmos Drive Dreams 这类世界模型，根据已有驾驶场景生成新的仿真数据，用来补充训练和测试里缺少的情况，而不是只靠实车采集。</p>

<p><a href="/">返回主页</a></p>

</div>
