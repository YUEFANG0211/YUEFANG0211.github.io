---
title: "NIO"
permalink: /work/nio
excerpt: "Data algorithms internship: reinforcement learning for driving perception and planning, VLA evaluation, and long-tail scene synthesis."
---
<style>
  .work-page p { text-align: justify; }
  .work-page h2 { margin-top: 1.6rem; }
  .work-page figure { margin: 1.2rem 0 1.4rem; text-align: center; }
  .work-page figcaption { color: #666; font-size: 0.95rem; margin-top: 0.45rem; }
  .work-page img { max-width: 100%; border-radius: 8px; box-shadow: 0 4px 16px rgba(0,0,0,0.12); }
</style>

<div class="work-page">

<p>蔚来 · 北京 · 自动驾驶研发数据算法 · 数据算法实习生 · 2025.02–06</p>

<p>在蔚来做的是驾驶数据怎么把视觉语言模型训得更稳。工作分三块：用强化学习做检测和路径规划，在仿真里评估驾驶 VLA，以及用思维链和扩散模型补长尾场景。</p>

<figure>
  <img src="/images/nio-intern.png" alt="NIO work on reinforcement learning, driving VLA evaluation, and long-tail scene synthesis." />
  <figcaption>检测与规划、仿真里的 VLA，以及长尾场景补充。</figcaption>
</figure>

<h2>强化学习与驾驶任务</h2>
<p>检测覆盖两类目标。红绿灯包括车道级灯、左转和直行待行区、主辅路、一般道路，以及特殊车辆专用灯。施工设施包括水马、锥桶、石墩、三角标、短杆和红色警告。路径规划则按速度和方向来做：速度有加速、减速、匀速和停车，方向有转弯、换道和直行。</p>
<p>数据来自内部库和 NuScenes。提问方式和思维链会先做丰富，再拿去训练。训练分两段，先监督微调，再用 GRPO、PPO 做强化微调，并和只做监督微调的结果对比，看强化学习在这些检测和规划任务上是否更稳。</p>

<h2>驾驶 VLA</h2>
<p>实习后段在 Carla 仿真里做 VLA 预研。调用 Bench2Drive，对 SimLingo、AutoVLA、Drive-A0 做训练和能力评估，看模型能不能根据场景给出后续轨迹。</p>

<h2>长尾场景补充</h2>
<p>现有数据缺长尾。做法是构造多样化思维链，引导模型把场景想清楚，再用生成式扩散模型把 NuScenes 图像转成不同天气、光照和环境。转换时尽量保住原来画面里车辆和行人的几何结构，让补进去的样本仍然能当训练数据用。</p>

<p><a href="/">返回主页</a></p>

</div>
