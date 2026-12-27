---
permalink: /
title: "About Me"
author_profile: true
news_sidebar: true
redirect_from: 
  - /about/
  - /about.html
---

I am a fourth-year Ph.D. student at [ECNU SA Labs](https://github.com/ecnusse), the Software Engineering Institute of [East China Normal University](https://english.ecnu.edu.cn/) (2023–) and the [Shanghai Innovation Institute](https://www.sii.edu.cn/) (SII), co-advised by [Prof. Chengcheng Wan](https://chengcheng-wan.github.io/) and [Prof. Ting Su](https://tingsu.github.io/). I am currently a visiting student at the [Test Lab](https://nus-test.github.io/people/) of the [National University of Singapore](https://www.nus.edu.sg/), advised by [Prof. Manuel Rigger](https://www.manuelrigger.at/).

My full name is 邵语辰 (Shào Yǔchén), say it like "shaw yoo-chun." The 辰 is the loong 🐲 of the Chinese zodiac, my zodiac sign. Outside the lab, you'll most likely find me learning languages (French at B1, plus some Spanish), travelling, or escaping into films, musicals, and history.

## Research Interests

My research centers on software engineering for AI and AI security. I study what happens when AI capabilities become part of real software systems: how they fail, how to test them effectively, and how to keep them dependable and secure. In the longer term, I aim to help developers build AI systems that are reliable and trustworthy by design.

<div class="research-flow">
  <div class="flow-stage">
    <div class="flow-dot">01</div>
    <div class="flow-title">Empirical Study</div>
    <div class="flow-desc">Understanding how AI components behave inside real software systems</div>
    <div class="flow-paper">Hydrangea · ICSE'25</div>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-stage">
    <div class="flow-dot">02</div>
    <div class="flow-title">Testing</div>
    <div class="flow-desc">Designing techniques that expose failure modes systematically</div>
    <div class="flow-paper">Datura · ISSTA'26</div>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-stage">
    <div class="flow-dot">03</div>
    <div class="flow-title">Mitigation</div>
    <div class="flow-desc">Detecting and recovering from failures at run time</div>
    <div class="flow-paper">Comfrey · ICSE'26</div>
  </div>
</div>

<div class="contact-note">
  <div>👋 I'm always happy to chat about my research or potential collaborations.</div>
  <div>Feel free to reach out at <a href="mailto:ycshao@stu.ecnu.edu.cn">ycshao@stu.ecnu.edu.cn</a>.</div>
</div>

## Publications
<h3 class="pub-year">Preprints</h3>
<div class="pub-item">
  <div class="pub-title">Understanding Tool-Mediated Interaction Failures in Agentic GUI Software: An Empirical Study</div>
  <div class="pub-authors"><span class="pub-name">Yuchen Shao</span>, Wenjing Liu, Yuheng Huang, Mengqian Xu, Ziqun Bao, Long Yang, Lei Ma, Ting Su, Chengcheng Wan*</div>
  <div class="pub-links"><a href="https://arxiv.org/abs/2610.31698">arXiv:2610.31698</a></div>
</div>

<div class="pub-item">
  <div class="pub-title">Dittany: Contribution-Guided Repair Framework for MAS Applications</div>
  <div class="pub-authors">Hanqi Sun, <span class="pub-name">Yuchen Shao</span>, Hanyi Si, Beibei Xu, Lisheng Wang, Chengcheng Wan*</div>
  <div class="pub-links"><a href="https://arxiv.org/abs/2610.42144">arXiv:2610.42144</a></div>
</div>

<div class="pub-item">
  <div class="pub-title">CheckerBench: Can Long-Horizon Agents Synthesize Static-Analysis Checkers?</div>
  <div class="pub-authors">Hang He, Li Wang, Hao Chen, <span class="pub-name">Yuchen Shao</span>, Yuling Shi, Lisheng Wang, Peiyang Liu, Goose Lin, Zaiyuan Wang, Haiying Sun, Ting Su, Chengcheng Wan*</div>
  <div class="pub-links"><a href="https://arxiv.org/abs/2610.07557">arXiv:2610.07557</a></div>
</div>

<h3 class="pub-year">2027</h3>
<div class="pub-item">
  <div class="pub-title">Harmful SFT Leaves a Continuous Trace in LLM Checkpoint Updates</div>
  <div class="pub-authors">Ziqun Bao, Xinyu Zhang, <span class="pub-name">Yuchen Shao</span>, Chengcheng Wan*</div>
  <div class="pub-venue">The Fifteenth International Conference on Learning Representations (ICLR 2027)</div>
</div>

<div class="pub-item">
  <div class="pub-title">FFSlim: An Efficient and Lightweight Format for Multi-modal Data Storage and Retrieval</div>
  <div class="pub-authors">Long Yang, Yu Mao, <span class="pub-name">Yuchen Shao</span>, Yumiao Zhao, Yaqi Li, Xuan Liu, Xiaolong Shen, Tao Yu, Gezi Li, Jing Wang, Chengcheng Wan*, Liang Shi*</div>
  <div class="pub-venue">IEEE Transactions on Computers (TC)</div>
</div>

<h3 class="pub-year">2026</h3>
<div class="pub-card">
  <div class="pub-card__media">
    <img src="/images/pub-datura.png" alt="Datura teaser" loading="lazy"/>
    <span class="pub-badge">ISSTA</span>
  </div>
  <div class="pub-card__body">
    <div class="pub-title">Datura: Progressive Red Teaming Testing for Tool Invocation Chain in LLM Agents</div>
    <div class="pub-authors"><span class="pub-name">Yuchen Shao</span>, Ziqun Bao, Yuheng Huang, Yuling Shi, Mingyu Weng, Yiwen Sun, Long Yang, Lei Ma, Ting Su, Chengcheng Wan*</div>
    <div class="pub-note">🥇 Awarded Artifact Available, Functional and Reusable Badges at ISSTA 2026 Artifact Evaluation</div>
    <div class="pub-venue">International Symposium on Software Testing and Analysis (ISSTA 2026)</div>
    <div class="pub-summary">We propose Datura, a progressive red-teaming approach to systematically stress the tool-invocation chains of LLM agents, exposing multi-step failures that single-step testing tends to miss.</div>
  </div>
</div>

<div class="pub-card">
  <div class="pub-card__media">
    <img src="/images/pub-comfrey.png" alt="Comfrey teaser" loading="lazy"/>
    <span class="pub-badge">ICSE</span>
  </div>
  <div class="pub-card__body">
    <div class="pub-title">Comfrey: Mitigating Integration Failures in LLM-enabled Software at Run-Time</div>
    <div class="pub-authors"><span class="pub-name">Yuchen Shao</span>, Yuheng Huang, Jiazhen Zou, Yuling Shi, Long Yang, Lei Ma, Ting Su, Chengcheng Wan*</div>
    <div class="pub-venue">International Conference on Software Engineering (ICSE 2026)</div>
    <div class="pub-summary">We present Comfrey, a run-time approach that detects and recovers from integration failures in LLM-enabled software, keeping applications functioning when model or system components misbehave.</div>
  </div>
</div>

<div class="pub-item">
  <div class="pub-title">Understanding the Fundamental Design Decisions of Retrieval-Augmented Generation Systems</div>
  <div class="pub-authors">Shengming Zhao, <span class="pub-name">Yuchen Shao</span>, Yuheng Huang, Jiayang Song, Zhijie Wang, Chengcheng Wan*, Lei Ma*</div>
  <div class="pub-venue">ACM Transactions on Software Engineering and Methodology (TOSEM 2026)</div>
  <div class="pub-links"><a href="https://arxiv.org/abs/2411.19463v2">Paper</a></div>
</div>

<div class="pub-item">
  <div class="pub-title">PADD: Prefix-based Attention Divergence Detector for LLM Jailbreaks</div>
  <div class="pub-authors">Ziqun Bao, Jiaqiang Niu, <span class="pub-name">Yuchen Shao</span>, Chengcheng Wan*</div>
  <div class="pub-venue">The Web Conference 2026 (WWW 2026)</div>
</div>

<div class="pub-item">
  <div class="pub-title">Understanding, Detecting, and Repairing Real-World In-Context-Learning-Based Text-to-SQL Errors</div>
  <div class="pub-authors">Jiawei Shen, Chengcheng Wan*, Ruoyi Qiao, Jiazhen Zou, Hang Xu, <span class="pub-name">Yuchen Shao</span>, Yueling Zhang, Weikai Miao, Geguang Pu*</div>
  <div class="pub-venue">The ACM International Conference on the Foundations of Software Engineering (FSE 2026)</div>
  <div class="pub-links"><a href="https://arxiv.org/abs/2501.09310">Paper</a></div>
</div>

<div class="pub-item">
  <div class="pub-title">OmniStore: Towards a Unified Standard for Cost-Efficient, High-Performance Multi-modal Storage</div>
  <div class="pub-authors">Long Yang, <span class="pub-name">Yuchen Shao</span>, Chengcheng Wan*, Liang Shi*</div>
  <div class="pub-venue">The 24th USENIX Conference on File and Storage Technologies (FAST 2026 WiPs and Posters)</div>
</div>

<h3 class="pub-year">2025</h3>
<div class="pub-card pub-card--narrow">
  <div class="pub-card__media">
    <img src="/images/pub-hydrangea.png" alt="Hydrangea teaser" loading="lazy"/>
    <span class="pub-badge">ICSE</span>
  </div>
  <div class="pub-card__body">
    <div class="pub-title">Are LLMs Correctly Integrated into Software Systems?</div>
    <div class="pub-authors"><span class="pub-name">Yuchen Shao</span>, Yuheng Huang, Jiawei Shen, Lei Ma, Ting Su, Chengcheng Wan*</div>
    <div class="pub-note">🥇 Awarded the ACM Artifacts Available Badge at ICSE 2025 Artifact Evaluation</div>
    <div class="pub-note">🥇 Awarded the 2025 Youth Outstanding Paper Award by the Shanghai Association for Artificial Intelligence</div>
    <div class="pub-venue">International Conference on Software Engineering (ICSE 2025)</div>
    <div class="pub-summary">We systematically study 100 open-source applications that integrate LLMs with RAG support and identify 18 defect patterns; 77% of the applications contain more than three types of integration defects. We provide systematic guidelines and an open-source defect library, Hydrangea.</div>
    <div class="pub-links"><a href="https://arxiv.org/abs/2407.05138">Paper</a> &middot; <a href="https://github.com/ecnusse/Hydrangea">Artifact</a></div>
  </div>
</div>

## Awards
1. National Scholarship, 2026
2. Joint Ph.D Student Scholarship, CSC, 2026
3. Third Prize, 11th Innovation and Entrepreneurship Competition, East China Normal University, 2026
4. CCF Research Achievement Prototype System Competition Outstanding Award, 2025
5. Outstanding Graduate Award, Shanghai, 2023
6. Shanghai Municipal Scholarship, 2022
7. Outstanding Volunteer, Shanghai University, 2020

## Service and Talks
1. [Review] Conference reviewer for TOSEM 2026
2. [Talk] "From Empirical Study to Runtime Mitigation: Addressing Integration Failures in LLM-Enabled Software" in NUS-TEST Lab, February 2026. [[Link](https://nus-test.github.io/event/260211/)]
3. [Review] Conference reviewer for WWW 2026
4. [Talk] "Are LLMs Correctly Integrated into Software Systems?" at ICSE '25, May 2025
5. [Teaching] TA of "Cloud Computing Technology", ECNU, 2023
