---
title: "EIM-MAS: Mitigating Communication Hallucination in Trustworthy Multi-Agent Systems"
collection: publications
category: manuscripts
permalink: /publication/eim-mas
excerpt: 'Reinforcement learning trains the communication network so explicit and implicit errors are not amplified across agents.'
date: 2025-09-01
venue: 'KAIS (CCF-B), in review'
codeurl: 'https://github.com/YUEFANG0211/EIM-MAS'
---
<style>
  .eim-page p { text-align: justify; }
  .eim-page figure { margin: 1.5rem 0; text-align: center !important; display: grid !important; justify-items: center !important; }
  .eim-page figcaption { display: block !important; text-align: center !important; margin: 0.5rem auto 0 !important; justify-self: center !important; width: 100% !important; }
  .eim-page img { max-width: 100%; border-radius: 8px; box-shadow: 0 4px 16px rgba(0,0,0,0.12); }
</style>

<div class="eim-page">
<p><a href="https://github.com/YUEFANG0211/EIM-MAS">Code</a></p>

<p>Embodied intelligence is an agent in the physical world. Most existing agents cooperate in the digital world. EIM-MAS connects the two: an error that spreads through communication becomes an action in the physical world. The work addresses the cascade of explicit and implicit errors in multi-agent communication. It models how information evolves over space and time in cooperative settings, then uses reinforcement learning to train the communication network together with a dynamic mask. Agents can separate erroneous messages during communication and coordinate in a differentiated way. First author. KAIS (CCF-B), in review.</p>

<p>具身智能是物理世界里的 agent，现有的 agent 多是数字世界的 agent。EIM-MAS 把通信幻觉接到具身协同上：错误若在通信里扩散，就会变成物理世界里的动作。针对多智能体系统显隐式错误信息级联放大问题，建模多机协同场景下信息的时空演化范式。EIM-MAS 用强化学习训练通信网络，并结合动态掩码机制，引导智能体在通信过程中解耦错误信息，实现差异化协同。</p>

<figure>
  <img src="/images/EIMMAS.png" alt="EIM-MAS communication network trained with reinforcement learning and a dynamic mask." />
  <figcaption>
    Fig. 1. EIM-MAS models information evolution across agents and trains the communication network with reinforcement learning and a dynamic mask.
  </figcaption>
</figure>
</div>
