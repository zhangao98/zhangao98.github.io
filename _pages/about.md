---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Zhan Gao is an Assistant Professor of Robotics in [the Department of Mechanical Engineering](https://mech.hku.hk/) at [the University of Hong Kong](https://www.hku.hk). His research mainly focuses on multi-robot systems, with particular interests in their information fusion, safety-critical control, and intelligent coordination.

He received his Ph.D. in Computer Science from the University of Cambridge, supervised by [Prof. Amanda Prorok](https://www.cst.cam.ac.uk/people/asp45), his M.S.E. in Systems Engineering from the University of Pennsylvania, supervised by [Prof. Alejandro Ribeiro](https://alelab.engineering.upenn.edu/alejandro-ribeiro/), and his M.Eng. in Signal and Information Processing from Peking University, supervised by Prof. Anhong Dang. Prior to joining the University of Hong Kong, he worked as a Research Associate in the Department of Electrical and Electronic Engineering at Imperial College London, hosted by [Prof. Deniz Gunduz](https://profiles.imperial.ac.uk/d.gunduz), and a Visiting Academic in the Department of Computer Science and Technology at the University of Cambridge, hosted by Prof. Amanda Prorok. 

His research has been published in leading journals and conferences, such as IEEE T-RO, TSP, TCOM, RA-L, CoRL, and ICRA. He has received several awards such as the Ganster Engineering Fellowship, the Manjushri Fellowship, and the Best Paper Award Finalist in IEEE MRS 2023. 

<style>
  .paper-list {
    display: grid;
    grid-template-columns: minmax(0, 1fr) min(240px, 35%);
    align-items: center;
    gap: 20px 24px;
    margin: 24px 0;
  }

  .paper-list > .full-row {
    grid-column: 1 / -1;
  }

  .paper-list > .openings-text {
    max-width: 760px;
    margin: 0;
  }

  .paper-list > img {
    display: block;
    width: 100%;
    height: auto;
    margin: 0;
    border-radius: 6px;
  }

  @media (min-width: 1200px) {
    .paper-list {
      grid-template-columns: max-content 240px;
    }

    .paper-list .paper-title {
      white-space: nowrap;
    }
  }
</style>

<div class="paper-list">
  <div style="max-width: 760px;">
    <p>Zhan Gao is an Assistant Professor of Robotics in <a href="https://mech.hku.hk/">the Department of Mechanical Engineering</a> at <a href="https://www.hku.hk">the University of Hong Kong</a>. His research mainly focuses on multi-robot systems, with particular interests in their information fusion, safety-critical control, and intelligent coordination.</p>

    <p>He received his Ph.D. in Computer Science from the University of Cambridge, supervised by <a href="https://www.cst.cam.ac.uk/people/asp45">Prof. Amanda Prorok</a>, his M.S.E. in Systems Engineering from the University of Pennsylvania, supervised by <a href="https://alelab.engineering.upenn.edu/alejandro-ribeiro/">Prof. Alejandro Ribeiro</a>, and his M.Eng. in Signal and Information Processing from Peking University, supervised by Prof. Anhong Dang. Prior to joining the University of Hong Kong, he worked as a Research Associate in the Department of Electrical and Electronic Engineering at Imperial College London, hosted by <a href="https://profiles.imperial.ac.uk/d.gunduz">Prof. Deniz Gunduz</a>, and a Visiting Academic in the Department of Computer Science and Technology at the University of Cambridge, hosted by Prof. Amanda Prorok.</p>

    <p style="margin-bottom: 0;">His research has been published in leading journals and conferences, such as IEEE T-RO, TSP, TCOM, RA-L, CoRL, and ICRA. He has received several awards such as the Ganster Engineering Fellowship, the Manjushri Fellowship, and the Best Paper Award Finalist in IEEE MRS 2023.</p>
  </div>
  <img src="{{ '/images/openings.png' | relative_url }}" alt="">

  <div class="full-row">
    <h1 style="color: #8C1515; margin-top: 0;">Openings</h1>
    <p class="openings-text" style="max-width: 760px; margin: 0;">
      I am always looking for strong candidates to join the lab as
      <strong>PostDoc / PhD / RA / Interns / Visiting Students</strong>.
      We welcome applicants interested in automatic control, robot learning,
      foundation models, multimodal sensing, and multi-robot communications.
      Students who have hands-on experience working with real robots or are
      familiar with data communication mechanisms on real hardware are preferred.
      If you are an <strong>HKU student (BEng. or MSc.)</strong> interested in doing
      research with me, please feel free to drop me an email.
    </p>
  </div>

  <div class="full-row">
    <h1 style="color: #2e59b8; margin-top: 0;">Selected Publications</h1>
    <p style="margin-bottom: 0;">
      For the full publication list, please see the
      <a href="{{ '/publications/' | relative_url }}">publication page</a>.
    </p>
  </div>
  
  <div>
    <span class="paper-title">Co-Optimizing Reconfigurable Environments and Policies for Decentralized Multi-Agent Navigation</span><br>
    <strong>Zhan Gao</strong>, Guang Yang, and Amanda Prorok<br>
    <strong><em>IEEE Transactions on Robotics (T-RO)</em></strong>, 2025
    &middot; <strong><em>Media Promotion by T-RO</em></strong>
  </div>
  <img src="{{ '/images/TRO26.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Graph Neural Networks Over the Air for Decentralized Tasks in Wireless Networks</span><br>
    <strong>Zhan Gao</strong> and Deniz Gunduz<br>
    <strong><em>IEEE Transactions on Signal Processing (TSP)</em></strong>, 2025
  </div>
  <img src="{{ '/images/AirGNN_TSP26.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Concrete Multi-Agent Path Planning Enabling Kinodynamically Aggressive Maneuvers</span><br>
    Keisuke Okumura, Guang Yang, <strong>Zhan Gao</strong>, Heedo Woo, and Amanda Prorok<br>
    <strong><em>IEEE Robotics and Automation Letters (RA-L)</em></strong>, 2026
  </div>
  <img src="{{ '/images/RAL26.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Risk-Aware Co-Optimization for Multi-Robot Control under Execution Uncertainty</span><br>
    <strong>Zhan Gao</strong>, Antonio Marino, and Amanda Prorok<br>
    <strong><em>Nature Portfolio npj Robotics</em></strong>, 2026 - <strong><em>Homepage Hero Image by Nature Protfolio npj Robotics</em></strong>
  </div>
  <img src="{{ '/images/npj26.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">ReCoDe: Reinforcement Learning-based Dynamic Constraint Design for Multi-Agent Coordination</span><br>
    Michael Amir, Guang Yang, <strong>Zhan Gao</strong>, Keisuke Okumura, Heedo Woo, Amanda Prorok<br>
    <strong><em>Conference on Robot Learning (CoRL)</em></strong>, 2025
  </div>
  <img src="{{ '/images/CoRL25.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Provably Safe Online Multi-Agent Navigation in Unknown Environments</span><br>
    <strong><u>Zhan Gao</u></strong>, Guang Yang, Jasmine Bayrooti, and Amanda Prorok<br>
    <strong><em>Conference on Robot Learning (CoRL)</em></strong>, 2024
  </div>
  <img src="{{ '/images/CoRL24.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Environment Optimization for Multi-Agent Navigation</span><br>
    <strong><u>Zhan Gao</u></strong> and Amanda Prorok<br>
    <strong><em>IEEE International Conference on Robotics and Automation (ICRA)</em></strong>, 2023
  </div>
  <img src="{{ '/images/T-RO.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Online Control Barrier Functions for Decentralized Multi-Agent Navigation</span><br>
    <strong><u>Zhan Gao</u></strong>, Guang Yang, and Amanda Prorok<br>
    <strong><em>IEEE International Symposium on Multi-Robot & Multi-Agent Systems (MRS)</em></strong>, 2023 - <strong><em>Best Paper Award Finalist</em></strong>
  </div>
  <img src="{{ '/images/MRS23.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Wide and Deep Graph Neural Network with Distributed Online Learning</span><br>
    <strong><u>Zhan Gao</u></strong>, Fernando Gama, and Alejandro Ribeiro<br>
    <strong><em>IEEE Transactions on Signal Processing (TSP)</em></strong>, 2022
  </div>
  <img src="{{ '/images/TSP22.png' | relative_url }}" alt="">

  <div>
    <span class="paper-title">Stochastic Graph Neural Networks</span><br>
    <strong><u>Zhan Gao</u></strong>, Elvin Isufi, and Alejandro Ribeiro<br>
    <strong><em>IEEE Transactions on Signal Processing (TSP)</em></strong>, 2021
  </div>
  <img src="{{ '/images/TSP21.png' | relative_url }}" alt="">
</div>

For the full publication list, please see the [publication page](https://zhangao98.github.io/publications/).

