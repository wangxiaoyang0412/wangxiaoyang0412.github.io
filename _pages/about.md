---
permalink: /
title: ""
excerpt: ""
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

{% include home-profile.html %}

# Research {#research}

<div class="research-overview">
  <p class="research-overview__statement">Clinical AI can be accurate on average yet still fail the patients who need it most — by being unfair, opaque, or confidently wrong. My research targets these failure modes across three connected directions: <em>fair and interpretable prediction</em>, <em>multimodal patient modeling</em>, and <em>reliable medical agents</em>. Currently, my dissertation asks when multi-agent LLM systems in medicine deserve our trust: when they agree, do they actually reason alike?</p>

  <div class="research-direction">
    <h2>Fairness &amp; Explainability</h2>
    <p>I develop learning and optimization methods that make clinical prediction more equitable across demographic groups while preserving predictive performance. This work includes <a href="https://arxiv.org/abs/2501.13219">multi-attribute fairness</a> <span class="research-venue">IEEE ICHI 2025</span>, <a href="https://link.springer.com/chapter/10.1007/978-3-031-95838-0_47">reconciling fairness and accuracy gradients</a> <span class="research-venue">AIME 2025</span>, <a href="https://doi.org/10.1109/JBHI.2026.3733584">FairMoE-Health</a> <span class="research-venue">IEEE J-BHI</span>, and explainable prediction for <a href="https://arxiv.org/abs/2404.13139">sepsis mortality</a> and <a href="https://arxiv.org/abs/2404.03833">treatment completion</a>.</p>
  </div>

  <div class="research-direction">
    <h2>Multimodal Learning</h2>
    <p>Patients rarely present as a single data type. My multimodal work builds robust representations from whatever combination of modalities is available: <a href="https://arxiv.org/abs/2508.21793">MoE-Health</a> <span class="research-venue">ACM BCB 2025</span> routes heterogeneous health data through a mixture-of-experts design, and <a href="https://doi.org/10.1016/j.patcog.2025.112970">DeepSelective</a> <span class="research-venue">Pattern Recognition</span> pairs feature selection with compression so EHR prognosis models stay interpretable.</p>
  </div>

  <div class="research-direction">
    <h2>Medical Agents</h2>
    <p>When a panel of LLM agents agrees on an answer, should we believe it? My work builds medical agent systems and probes exactly that question: <a href="https://link.springer.com/article/10.1007/s41666-026-00239-7">MediHive</a> <span class="research-venue">J Healthc Inform Res</span> coordinates specialized agents without a central controller, and a <a href="https://arxiv.org/abs/2508.21803">collaborative multi-agent architecture</a> <span class="research-venue">ACM BCB 2025</span> detects clinical problems from SOAP notes. Agreement alone can mislead: <a href="https://aclanthology.org/2026.emnlp-main.1780.pdf">The Consistency Illusion</a> <span class="research-venue">EMNLP 2026</span> shows that debate can align answers while reasoning quietly drifts apart, <a href="https://arxiv.org/abs/2610.07570">Unanimously Wrong</a> <span class="research-venue">NeurIPS 2026 GenAI4Health</span> certifies when a unanimous panel should abstain rather than answer, and <a href="https://arxiv.org/abs/2610.38215">Disparity Laundering</a> <span class="research-venue">EACL 2027</span> shows that team consensus can commit demographic bias that accuracy, agreement, and the agents' own rationales all miss.</p>
  </div>
</div>

# News {#news}

{% include news.html %}

{% include publications.html %}

<script src="{{ '/assets/js/home-interactions.js' | relative_url }}" defer></script>

# Background {#background}

{% if site.data.settings.background_view == "compact" %}

<div class="compact-background" aria-label="Education and honors">
  <section class="compact-background__col" aria-labelledby="compact-education">
    <h2 class="compact-background__title" id="compact-education">Education</h2>
    <ul class="edu-timeline">
      <li class="edu-timeline__item">
        <span class="edu-timeline__logo" aria-hidden="true"><img src="{{ '/images/institutions/drexel.png' | relative_url }}" alt=""></span>
        <div class="edu-timeline__body">
          <strong><a href="https://drexel.edu/">Drexel University</a></strong>
          <span class="edu-timeline__degree">Ph.D. in Information Science</span>
          <span class="edu-timeline__years">2022 &ndash; Present</span>
        </div>
      </li>
      <li class="edu-timeline__item">
        <span class="edu-timeline__logo" aria-hidden="true"><img src="{{ '/images/institutions/pitt.png' | relative_url }}" alt=""></span>
        <div class="edu-timeline__body">
          <strong><a href="https://www.pitt.edu/">University of Pittsburgh</a></strong>
          <span class="edu-timeline__degree">M.Sc. in Information Science</span>
          <span class="edu-timeline__years">2018 &ndash; 2020</span>
        </div>
      </li>
      <li class="edu-timeline__item">
        <span class="edu-timeline__logo" aria-hidden="true"><img src="{{ '/images/institutions/shnu.png' | relative_url }}" alt=""></span>
        <div class="edu-timeline__body">
          <strong><a href="https://www.shnu.edu.cn/">Shanghai Normal University</a></strong>
          <span class="edu-timeline__degree">B.Eng. in Telecommunication Engineering</span>
          <span class="edu-timeline__years">2014 &ndash; 2018</span>
        </div>
      </li>
    </ul>
  </section>

  <section class="compact-background__col" aria-labelledby="compact-awards">
    <h2 class="compact-background__title" id="compact-awards">Honors &amp; Awards</h2>
    <ul class="edu-timeline awards-timeline">
      <li class="edu-timeline__item">
        <div class="edu-timeline__body">
          <strong>The Institute for Healthcare Informatics (IHI) Student Award</strong>
          <span class="edu-timeline__years">2026</span>
        </div>
      </li>
      <li class="edu-timeline__item">
        <div class="edu-timeline__body">
          <strong>AIME 2025 Student Scholar Award</strong>
          <span class="edu-timeline__years">2025</span>
        </div>
      </li>
      <li class="edu-timeline__item">
        <div class="edu-timeline__body">
          <strong>IEEE ICHI 2025 Student Scholar Award</strong>
          <span class="edu-timeline__years">2025</span>
        </div>
      </li>
      <li class="edu-timeline__item">
        <div class="edu-timeline__body">
          <strong>Merit Student Researcher Scholarship, Chinese Academy of Sciences</strong>
          <span class="edu-timeline__years">2017</span>
        </div>
      </li>
      <li class="edu-timeline__item">
        <div class="edu-timeline__body">
          <strong>Second Prize Merit Scholarship, Shanghai Normal University</strong>
          <span class="edu-timeline__years">2016</span>
        </div>
      </li>
    </ul>
  </section>
</div>

{% else %}

<section class="background-module" aria-label="Education, work experience, and honors">
  <div class="background-module__grid">
    <section class="background-section" aria-labelledby="education">
      <h2 id="education"><span class="background-section__icon" aria-hidden="true"><i class="fas fa-graduation-cap"></i></span>Education</h2>
      <ul class="background-list">
        <li>
          <div class="background-item__identity">
            <span class="background-item__logo background-item__logo--drexel" aria-hidden="true"><img src="{{ '/images/institutions/drexel.png' | relative_url }}" alt=""></span>
            <div class="background-item__main">
              <strong><a href="https://drexel.edu/">Drexel University</a></strong>
              <span>Ph.D. in Information Science · Philadelphia, USA</span>
            </div>
          </div>
          <span class="background-item__date">Sep. 2022 &ndash; Jun. 2027</span>
        </li>
        <li>
          <div class="background-item__identity">
            <span class="background-item__logo" aria-hidden="true"><img src="{{ '/images/institutions/pitt.png' | relative_url }}" alt=""></span>
            <div class="background-item__main">
              <strong><a href="https://www.pitt.edu/">University of Pittsburgh</a></strong>
              <span>M.Sc. in Information Science · Pittsburgh, USA</span>
            </div>
          </div>
          <span class="background-item__date">Aug. 2018 &ndash; May 2020</span>
        </li>
        <li>
          <div class="background-item__identity">
            <span class="background-item__logo background-item__logo--shnu" aria-hidden="true"><img src="{{ '/images/institutions/shnu.png' | relative_url }}" alt=""></span>
            <div class="background-item__main">
              <strong><a href="https://www.shnu.edu.cn/">Shanghai Normal University</a></strong>
              <span>B.Eng. in Telecommunication Engineering · Shanghai, China</span>
            </div>
          </div>
          <span class="background-item__date">Sep. 2014 &ndash; Jun. 2018</span>
        </li>
      </ul>
    </section>

    <section class="background-section" aria-labelledby="experience">
      <h2 id="experience"><span class="background-section__icon" aria-hidden="true"><i class="fas fa-briefcase"></i></span>Work Experience</h2>
      <ul class="background-list">
        <li>
          <div class="background-item__identity">
            <span class="background-item__logo background-item__logo--citic" aria-hidden="true"><img src="{{ '/images/institutions/citic-bank.png' | relative_url }}" alt=""></span>
            <div class="background-item__main">
              <strong>Risk Management Engineer</strong>
              <span><a href="https://www.citicbank.com/about/introduction/brief/">China CITIC Bank</a> · Beijing, China</span>
            </div>
          </div>
          <span class="background-item__date">Sep. 2020 &ndash; Sep. 2022</span>
        </li>
        <li>
          <div class="background-item__identity">
            <span class="background-item__logo" aria-hidden="true"><img src="{{ '/images/institutions/sjtu.png' | relative_url }}" alt=""></span>
            <div class="background-item__main">
              <strong>Software Engineer Intern</strong>
              <span><a href="https://icisee.sjtu.edu.cn/kytd/673.html">Radar Institute</a> · Shanghai, China</span>
            </div>
          </div>
          <span class="background-item__date">Dec. 2017 &ndash; Jun. 2018</span>
        </li>
        <li>
          <div class="background-item__identity">
            <span class="background-item__logo background-item__logo--simit" aria-hidden="true"><img src="{{ '/images/institutions/simit.png' | relative_url }}" alt=""></span>
            <div class="background-item__main">
              <strong>Software Engineer Intern</strong>
              <span><a href="https://english.sim.cas.cn/">SIMIT</a> · Shanghai, China</span>
            </div>
          </div>
          <span class="background-item__date">Apr. 2017 &ndash; Jul. 2017</span>
        </li>
      </ul>
    </section>

    <section class="background-section background-section--honors" aria-labelledby="honors">
      <h2 id="honors"><span class="background-section__icon" aria-hidden="true"><i class="fas fa-award"></i></span>Honors &amp; Awards</h2>
      <ul class="background-list">
        <li>
          <div class="background-item__main"><strong>The Institute for Healthcare Informatics (IHI) Student Award</strong></div>
          <time class="background-item__date" datetime="2026-06">Jun. 2026</time>
        </li>
        <li>
          <div class="background-item__main"><strong>AIME 2025 Student Scholar Award</strong></div>
          <time class="background-item__date" datetime="2025-06">Jun. 2025</time>
        </li>
        <li>
          <div class="background-item__main"><strong>IEEE ICHI 2025 Student Scholar Award</strong></div>
          <time class="background-item__date" datetime="2025-06">Jun. 2025</time>
        </li>
        <li>
          <div class="background-item__main"><strong>Merit Student Researcher Scholarship, Chinese Academy of Sciences</strong></div>
          <time class="background-item__date" datetime="2017-10">Oct. 2017</time>
        </li>
        <li>
          <div class="background-item__main"><strong>Second Prize Merit Scholarship, Shanghai Normal University</strong></div>
          <time class="background-item__date" datetime="2016-10">Oct. 2016</time>
        </li>
      </ul>
    </section>
  </div>
</section>

{% endif %}

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

# Academic Service {#service}

<section class="service-module" aria-label="Academic service">
  <div class="service-module__group">
    <h2 class="service-module__role"><span class="service-module__icon" aria-hidden="true"><i class="fas fa-book-open"></i></span>Journal Reviewer</h2>
    <ul class="service-journals">
      <li><a href="https://academic.oup.com/jamia">Journal of the American Medical Informatics Association</a></li>
      <li><a href="https://link.springer.com/journal/41666">Journal of Healthcare Informatics Research</a></li>
      <li><a href="https://dl.acm.org/journal/health">ACM Transactions on Computing for Healthcare</a></li>
      <li><a href="https://www.sciencedirect.com/journal/medical-image-analysis">Medical Image Analysis</a></li>
      <li><a href="https://cis.ieee.org/publications/t-neural-networks-and-learning-systems">IEEE Transactions on Neural Networks and Learning Systems</a></li>
      <li><a href="https://link.springer.com/journal/10994">Machine Learning</a></li>
      <li><a href="https://link.springer.com/journal/40537">Journal of Big Data</a></li>
      <li><a href="https://www.sciencedirect.com/journal/information-processing-and-management">Information Processing &amp; Management</a></li>
      <li><a href="https://signalprocessingsociety.org/publications-resources/ieee-transactions-information-forensics-and-security">IEEE Transactions on Information Forensics and Security</a></li>
      <li><a href="https://www.sciencedirect.com/journal/computers-and-electrical-engineering">Computers &amp; Electrical Engineering</a></li>
    </ul>
  </div>

  <div class="service-module__group">
    <h2 class="service-module__role"><span class="service-module__icon" aria-hidden="true"><i class="fas fa-users"></i></span>Conference Reviewer</h2>
    <ul class="service-list">
      <li>
        <div class="service-item__main"><span class="service-item__code">FAccT</span><a href="https://facctconference.org/2027/">ACM Conference on Fairness, Accountability, and Transparency</a></div>
        <span class="service-item__term">2027</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">IEEE ICHI</span><a href="https://ichi2027.github.io/ICHI2027/">IEEE International Conference on Healthcare Informatics</a></div>
        <span class="service-item__term">2025 &middot; 2026 &middot; 2027</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">AMIA</span><a href="https://amia.org/education-events/amia-2026-annual-symposium">AMIA Annual Symposium</a></div>
        <span class="service-item__term">2026</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">DT4HS</span><a href="https://dt4hs.org/">Digital Twins for Health Society Annual Meeting</a></div>
        <span class="service-item__term">2026</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">IEEE BHI</span><a href="https://bhi.embs.org/2026/">IEEE-EMBS International Conference on Biomedical and Health Informatics</a></div>
        <span class="service-item__term">2026</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">IEEE ICME</span><a href="https://2026.ieeeicme.org/">IEEE International Conference on Multimedia and Expo</a></div>
        <span class="service-item__term">2026</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">WWW</span><a href="https://www2026.thewebconf.org/">The ACM Web Conference</a></div>
        <span class="service-item__term">2026</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">AAAI</span><a href="https://aaai.org/conference/aaai/aaai-25/">AAAI Conference on Artificial Intelligence</a></div>
        <span class="service-item__term">2025</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">ICLR</span><a href="https://iclr.cc/Conferences/2025">International Conference on Learning Representations</a></div>
        <span class="service-item__term">2025</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">ICWSM</span><a href="https://www.icwsm.org/2025/">International AAAI Conference on Web and Social Media</a></div>
        <span class="service-item__term">2025</span>
      </li>
      <li>
        <div class="service-item__main"><span class="service-item__code">NeurIPS</span><a href="https://neurips.cc/Conferences/2024">Conference on Neural Information Processing Systems</a></div>
        <span class="service-item__term">2024</span>
      </li>
    </ul>
  </div>
</section>

# Teaching Experience {#teaching}

<section class="teaching-module" aria-label="Teaching experience">
  <div class="teaching-module__group">
    <h2 class="teaching-module__role"><span class="teaching-module__icon" aria-hidden="true"><i class="fas fa-chalkboard-teacher"></i></span>Teaching Assistant · <a href="https://drexel.edu/">Drexel University</a></h2>
    <ul class="teaching-list">
      <li>
        <div class="teaching-item__main"><span class="teaching-item__code">INFO 103</span><strong>Introduction to Data Science</strong></div>
        <span class="teaching-item__term">Winter &amp; Spring 2026</span>
      </li>
      <li>
        <div class="teaching-item__main"><span class="teaching-item__code">INFO 152</span><strong>Web Systems &amp; Services II</strong></div>
        <span class="teaching-item__term">Spring 2026</span>
      </li>
      <li>
        <div class="teaching-item__main"><span class="teaching-item__code">INFO 250</span><strong>Information Visualization</strong></div>
        <span class="teaching-item__term">Spring 2026</span>
      </li>
      <li>
        <div class="teaching-item__main"><span class="teaching-item__code">INFO 623</span><strong>Social Network Analysis</strong></div>
        <span class="teaching-item__term">Spring 2026</span>
      </li>
      <li>
        <div class="teaching-item__main"><span class="teaching-item__code">INFO 212</span><strong>Data Science Programming I</strong></div>
        <span class="teaching-item__term">Fall 2024</span>
      </li>
    </ul>
  </div>

  <div class="teaching-module__group">
    <h2 class="teaching-module__role"><span class="teaching-module__icon" aria-hidden="true"><i class="fas fa-chalkboard-teacher"></i></span>Teaching Assistant · <a href="https://www.shnu.edu.cn/">Shanghai Normal University</a></h2>
    <ul class="teaching-list">
      <li>
        <div class="teaching-item__main"><strong>Digital Switching</strong></div>
        <span class="teaching-item__term">Spring 2017</span>
      </li>
    </ul>
  </div>
</section>

<!-- # 💻 Misc
- *2020.09 - 2022.09* &nbsp;Cloud Software Engineer (*Full-time*), [China CITIC Bank](https://www.group.citic/en/Diversified_Portfolio/Finance/Bank/), Beijing, China.
- *2017.12 - 2018.06* &nbsp;Software Engineer (*Intern*), RI, Shanghai, China.
- *2017.04 - 2017.07* &nbsp;Software Engineer (*Intern*), [SIMIT](http://english.sim.cas.cn/), Shanghai, China. -->

{% include visitor-map.html %}
