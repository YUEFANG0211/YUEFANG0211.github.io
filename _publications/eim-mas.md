---
title: "EIM-MAS: Mitigating Explicit and Implicit Social Bias Propagation in Multi-Agent Systems"
collection: publications
category: manuscripts
permalink: /publication/eim-mas
excerpt: 'A communication-structure framework that reduces explicit and implicit social bias propagation in multi-agent systems.'
date: 2025-09-01
venue: 'KAIS (CCF-B), under review'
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

<p>Social biases in pre-trained language models can propagate through multi-agent communication topologies. We define explicit propagation as the transmission of biased content along topological paths, and implicit propagation as the spread of biased decision-making preferences through agent interactions. Existing debiasing methods mostly modify collaboration workflows or constrain agent behavior, which often leads to capability degradation and information loss. Moreover, they remain insufficient in mitigating both explicit and implicit bias propagation. In this paper we propose a framework for explicit and implicit social bias propagation mitigation in multi-agent systems (EIM-MAS). First, we build BP-Graph, a graph-based structure for modeling the spatiotemporal evolution of bias propagation. We then build a dynamic communication network that drives multi-agent discussion to identify explicit and implicit biased nodes via two training stages. Stage one uses a bias-isolation mask to establish basic undifferentiated discussion capabilities. Stage two derives a communication-aware mask from BP-Graph to enable differentiated discussion. The detected nodes would refine BP-Graph and guide constrained re-reasoning along communication paths to produce neutral outputs. Empirical evaluation across diverse multi-agent benchmarks shows that EIM-MAS consistently reduces both kinds of social bias while improving task performance, validating communication structure utilization and optimization as an effective direction for systematic bias mitigation in multi-agent systems.</p>

<figure>
  <img src="/images/EIMMAS.png" alt="Overview of EIM-MAS: BP-Graph initialization, debiasing along the graph, and two-stage discussion masks." />
  <figcaption>Fig. 1. Overview of EIM-MAS under a sequential neighborhood multi-agent interaction paradigm.</figcaption>
</figure>

<figure>
  <img src="/images/eim-bbq.png" alt="Heatmap of explicit bias scores on BBQ for EIM-MAS and comparison methods." />
  <figcaption>Fig. 2. Explicit bias mitigation performance on BBQ (bias scores).</figcaption>
</figure>
</div>
