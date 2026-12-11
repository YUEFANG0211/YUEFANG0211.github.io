---
title: "NIO"
permalink: /work/nio
layout: work
excerpt: "Data algorithms internship: reinforcement learning for driving perception and planning, VLA evaluation, and long-tail scene synthesis."
---

<p>蔚来 · 北京 · 自动驾驶研发数据算法 · 数据算法实习生 · 2025.02–06</p>

<p>在蔚来做的是驾驶数据怎么把视觉语言模型训得更稳。工作包括强化学习下的检测和路径规划、思维链和长尾场景补充，以及驾驶 VLA 的评估与复现。</p>

<h2>强化学习训练探索</h2>
<p>检测和规划都先做监督微调，再用强化学习继续训，并和只做监督微调的结果对比。训练时同时看格式、定位、置信和损失这几条曲线，确认这一轮有没有在往上走。</p>

<figure>
  <img src="/images/nio-r1-1.png" alt="Training curves for format reward, IoU reward, confidence, reward standard deviation, total reward, and loss." />
  <figcaption>一次强化学习训练里，格式、定位、置信、奖励和损失随步数的变化。</figcaption>
</figure>

<h2>红绿灯检测</h2>
<p>红绿灯包括车道级灯、左转和直行待行区、主辅路、一般道路，以及特殊车辆专用灯。施工设施包括水马、锥桶、石墩、三角标、短杆和红色警告。下图是各类别检测结果的一次记录。</p>

<figure>
  <img src="/images/nio-tld.jpg" alt="Traffic-light detection notes and per-category accuracy tables." />
  <figcaption>红绿灯检测：车道级、待行区、主辅路等类别的结果记录。</figcaption>
</figure>

<h2>路径规划</h2>
<p>路径规划按速度和方向来做。速度有加速、减速、匀速和停车，方向有转弯、换道和直行。数据来自开源驾驶数据，提问方式和答案组合会先做统计，再拿去对比监督微调和强化学习。</p>

<figure>
  <img src="/images/nio-planning.jpg" alt="Counts of speed and direction answers under supervised finetuning and GRPO." />
  <figcaption>路径规划样本里，速度和方向组合在监督微调和强化学习两侧的出现次数。</figcaption>
</figure>

<h2>长尾场景数据补充</h2>
<p>现有数据缺长尾。用生成式扩散模型把驾驶图像转成不同天气、光照和环境，尽量保住原来画面里车辆和行人的几何结构，让补进去的样本仍然能当训练数据用。</p>

<figure>
  <img src="/images/nio-gen.png" alt="An original street scene beside generated variants with different weather and appearance." />
  <figcaption>同一段街景的原图，以及补充出来的不同天气和外观。</figcaption>
</figure>

<h2>CoT 数据生成</h2>
<p>检测和规划之外，另外构造多样化思维链，把场景里的目标和动作判断写成逐步的说明，作为模型思考用的训练样本。</p>

<figure>
  <img src="/images/nio-cot.png" alt="An example of generated chain-of-thought driving data." />
  <figcaption>一条思维链样本：先定位目标，再说明为什么采取这个动作。</figcaption>
</figure>

<h2>Drive-π0 复现</h2>
<p>实习后段也在仿真和开源数据上做驾驶 VLA。其中一块是复现 Drive-π0，对照预测轨迹和真值轨迹。Carla 里还调用 Bench2Drive，对 SimLingo、AutoVLA 做训练和能力评估。</p>

<figure>
  <img src="/images/nio-drivemoe.png" alt="One open-loop trajectory comparing the predicted path with ground truth." />
  <figcaption>Drive-π0 复现中的一帧：预测轨迹和真值轨迹。</figcaption>
</figure>

<p><a href="/">返回主页</a></p>
