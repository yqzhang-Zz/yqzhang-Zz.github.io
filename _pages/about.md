---
permalink: /
title: ''
excerpt: ''
author_profile: true
redirect_from:
- /about/
- /about.html
ap_lang: en
ap_section: home
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<nav class="ap-contents" aria-label="On this page"><a href="#news" target="_self">News</a><a href="#publications" target="_self">Research</a><a href="#honors-and-awards" target="_self">Honors</a><a href="#educations" target="_self">Education</a><a href="#career" target="_self">Career</a><a href="#invited-talks" target="_self">Invited Talks</a></nav>
<span class='anchor' id='about-me'></span>

<h1 style="border-bottom: none; margin-bottom: 8px; padding-bottom: 0;">👨‍🏫 About Me</h1>
<div style="display: flex; align-items: flex-end; margin-top: 4px; margin-bottom: 20px;">
  <div style="width: 200px; height: 3px; background-color: #1A365D;"></div>
  <div style="flex-grow: 1; height: 1px; background-color: #1A365D;"></div>
</div>

{% assign profile = site.data.academic_profile %}
{% assign current = profile.employment["job-0"] %}

I am a **{{ current.position_en }} and {{ current.supervisor_en }}** in the {{ profile.identity.unit_en }} at [{{ profile.identity.institution_en }} (SCUT)](https://www.scut.edu.cn/new/) and a member of the [Biomedical Informatics Lab](https://www2.scut.edu.cn/bioinformatics/main.htm) led by [Prof. Hongmin Cai](https://www2.scut.edu.cn/ft/2023/1201/c45109a527919/page.htm). I received my B.Eng. from SCUT in 2013 and my M.Sc. and Ph.D. from [Hong Kong Baptist University (HKBU)](https://www.hkbu.edu.hk/en.html) in 2014 and 2019, respectively, under the supervision of [Prof. Yiu-ming Cheung](https://www.comp.hkbu.edu.hk/~ymc/).

My research focuses on **Machine Learning** and **Data Science**. I collaborate closely with [Yang Lu](https://jasonyanglu.github.io/) at Xiamen University and [Mengke Li](https://keke921.github.io/) at Shenzhen University. My research interests include **Machine Learning on Heterogeneous Data**, **Weakly Supervised and Unsupervised Federated Learning**, **Non-stationary Data Analysis**, and **Large Language Models and AI for Science**.

I have published {{ profile.metrics.publications_total.en_phrase }} in journals and conferences including **TPAMI, TNNLS, TCYB, SIGMOD, SIGKDD, ICLR, ICML, NeurIPS, and CVPR**, with **two ESI Highly Cited Papers and one ESI Hot Paper**. I have led two projects funded by the National Natural Science Foundation of China (NSFC) and five provincial or ministerial projects. I was named a Guangdong Young Pearl River Scholar in 2025 and was selected for Shenzhen’s High-Level Talent Program (Category C, 2016–2021).

I currently serve as an **Associate Editor** of *IEEE Transactions on Emerging Topics in Computational Intelligence* (TETCI). My honors include the Second Prize of the Guangdong Provincial Science and Technology Progress Award, several Best Paper Awards, the IEEE TETCI Outstanding Associate Editor Performance Award, and the MOE-Huawei “Intelligent Base” Pioneer Teacher Award.

<!--
<a href='https://scholar.google.com/citations?user=EnqM5F4AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>.
<a href='https://scholar.google.com/citations?user=EnqM5F4AAAAJ' target='_blank'><img src="https://img.shields.io/badge/citations-805-9cf?logo=Google%20Scholar&labelColor=f6f6f6&style=flat"></a>
-->



<span class='anchor' id="news"></span>

<h1 style="border-bottom: none; margin-bottom: 8px; padding-bottom: 0;">🔥 News</h1>
<div style="display: flex; align-items: flex-end; margin-top: 4px; margin-bottom: 20px;">
  <div style="width: 200px; height: 3px; background-color: #1A365D;"></div>
  <div style="flex-grow: 1; height: 1px; background-color: #1A365D;"></div>
</div>
{% include academic-news-preview.html %}


{% include research.html %}

<span class='anchor' id="honors-and-awards"></span>

<h1 style="border-bottom: none; margin-bottom: 8px; padding-bottom: 0;">🏆 Honors & Awards</h1>
<div style="display: flex; align-items: flex-end; margin-top: 4px; margin-bottom: 20px;">
  <div style="width: 200px; height: 3px; background-color: #1A365D;"></div>
  <div style="flex-grow: 1; height: 1px; background-color: #1A365D;"></div>
</div>
- *2026/06*: IEEE TETCI Outstanding Associate Editor Performance Award
- *2026/03*: Outstanding Advisor for Innovation and Entrepreneurship Education, Guangdong University of Technology
- *2026/01*: Outstanding Postgraduate Supervisor, Guangdong University of Technology
- *2025/12*: Outstanding Editorial Board Member, Journal of Guangdong University of Technology
- *2024/12*: Excellent Reviewer, ACM SIGKDD 2025
- *2024/08*: Second Prize of Guangdong Provincial Science and Technology Progress Award (2023)
- *2024/08*: Best Paper Award, The 6th IEEE International Conference on Data-driven Optimization of Complex Systems (DOCS 2024)
- *2022/09*: MOE-Huawei "Intelligent Base" Pioneer Teacher Award
- *2021/06*: First Prize, Young Teachers' Teaching Competition, School of Computer Science, Guangdong University of Technology
- *2019/12*: Research Performance Award, Department of Computer Science, Hong Kong Baptist University
- *2019/08*: Champion, Postgraduate Research Paper Competition, IEEE Computational Intelligence Society (CIS) Hong Kong Chapter
- *2018/10*: Best Student Paper Award, The 24th International Symposium on Methodologies for Intelligent Systems (ISMIS 2018), Springer
- *2014/06*: Merit Scholarship, Department of Computer Science, Hong Kong Baptist University
- *2014/01*: Merit Scholarship, Department of Computer Science, Hong Kong Baptist University



<span class='anchor' id="educations"></span>

<h1 style="border-bottom: none; margin-bottom: 8px; padding-bottom: 0;">👨‍🎓 Education</h1>
<div style="display: flex; align-items: flex-end; margin-top: 4px; margin-bottom: 20px;">
  <div style="width: 200px; height: 3px; background-color: #1A365D;"></div>
  <div style="flex-grow: 1; height: 1px; background-color: #1A365D;"></div>
</div>
- *{{ site.data.academic_profile.education["edu-1"].start | replace: "-", "/" }} - {{ site.data.academic_profile.education["edu-1"].end | replace: "-", "/" }}*: Ph.D. in Computer Science, Hong Kong Baptist University 
<br><span style="font-size: 0.85em; color: #666;">(Supervisor: Yiu-ming Cheung (Chair Professor, IEEE Fellow, AAAS Fellow, and IAPR Fellow)</span>
- *{{ site.data.academic_profile.education["edu-2"].start | replace: "-", "/" }} - {{ site.data.academic_profile.education["edu-2"].end | replace: "-", "/" }}*: M.Sc. in Computer Science, Hong Kong Baptist University
- *{{ site.data.academic_profile.education["edu-3"].start | replace: "-", "/" }} - {{ site.data.academic_profile.education["edu-3"].end | replace: "-", "/" }}*: B.Eng. in Biomedical Engineering, South China University of Technology
- *{{ site.data.academic_profile.education["edu-4"].start | replace: "-", "/" }} - {{ site.data.academic_profile.education["edu-4"].end | replace: "-", "/" }}*: Science Class, Shenzhen Hongling High School

<span class='anchor' id="career"></span>

<h1 style="border-bottom: none; margin-bottom: 8px; padding-bottom: 0;">💻 Career</h1>
<div style="display: flex; align-items: flex-end; margin-top: 4px; margin-bottom: 20px;">
  <div style="width: 200px; height: 3px; background-color: #1A365D;"></div>
  <div style="flex-grow: 1; height: 1px; background-color: #1A365D;"></div>
</div>
- *{{ site.data.academic_profile.employment["job-0"].start | replace: "-", "/" }} - Current*: {{ site.data.academic_profile.employment["job-0"].position_en }}, School of Future Technology, South China University of Technology
- *{{ site.data.academic_profile.employment["job-1"].start | replace: "-", "/" }} – {{ site.data.academic_profile.employment["job-1"].end | replace: "-", "/" }}*: Professor, School of Computer Science and Technology, Guangdong University of Technology
- *{{ site.data.academic_profile.employment["job-2"].start | replace: "-", "/" }} – {{ site.data.academic_profile.employment["job-2"].end | replace: "-", "/" }}*: Visiting Scholar, Department of Computer Science, Hong Kong Baptist University
- *{{ site.data.academic_profile.employment["job-3"].start | replace: "-", "/" }} – {{ site.data.academic_profile.employment["job-3"].end | replace: "-", "/" }}*: Associate Professor, School of Computer Science and Technology, Guangdong University of Technology
- *{{ site.data.academic_profile.employment["job-4"].start | replace: "-", "/" }} – {{ site.data.academic_profile.employment["job-4"].end | replace: "-", "/" }}*: Lecturer, School of Computer Science and Technology, Guangdong University of Technology
- *{{ site.data.academic_profile.employment["job-5"].start | replace: "-", "/" }} – {{ site.data.academic_profile.employment["job-5"].end | replace: "-", "/" }}*: Postdoctoral Fellow, Department of Computer Science, Hong Kong Baptist University
- *{{ site.data.academic_profile.employment["job-6"].start | replace: "-", "/" }} – {{ site.data.academic_profile.employment["job-6"].end | replace: "-", "/" }}*: Senior Research Assistant, Department of Computer Science, Hong Kong Baptist University

<span class='anchor' id="invited-talks"></span>

<h1 style="border-bottom: none; margin-bottom: 8px; padding-bottom: 0;">💬 Invited Talks</h1>
<div style="display: flex; align-items: flex-end; margin-top: 4px; margin-bottom: 20px;">
  <div style="width: 200px; height: 3px; background-color: #1A365D;"></div>
  <div style="flex-grow: 1; height: 1px; background-color: #1A365D;"></div>
</div>

- *2026/06*: AI-Empowered Innovation and Entrepreneurship: Transformation and Workflow Design, Hong Kong Huashang Science & Education Group
- *2026/05*: Reshaping Higher Education and Innovation in the Era of Large Language Models, Hong Kong Huashang Science & Education Group
- *2025/12*: Clustering Analysis of Complex Distributed Data under Dynamic Environments, Shanxi University (SXU)
- *2024/12*: Clustering Complex Data Under Dynamic Environments, Northeastern University (NEU) / State Key Laboratory of Synthetical Automation for Process Industries
- *2024/12*: Clustering Analysis of Complex Data under Dynamic Environments, Guangdong University of Technology (GDUT)
- *2023/11*: Learning from Complex Data with Cross-Coupled Heterogeneous Attributes, Southern University of Science and Technology (SUSTech)
- *2021/04*: Insights into AI Research: A Dual Perspective from Authors and Reviewers, Guangdong University of Technology (GDUT)
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

<div style="margin-top: 60px;">
  
  <div style="height: 1px; background: linear-gradient(to right, transparent, #cbd5e1, transparent);"></div>

  <div style="background: linear-gradient(to right, transparent, rgba(241, 245, 249, 0.8), transparent); padding: 40px 0 30px 0;">
    
    <div style="display: flex; justify-content: center; align-items: center; flex-wrap: wrap; gap: 50px;">
      
      <div style="text-align: left; line-height: 1.8;">
        
        <div style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px; color: #4b5563;">
          📊 Visitor Statistics
        </div>
        
        <div style="color: #64748b; font-size: 0.9em;">
          <script async src="//busuanzi.ibruce.info/busuanzi/2.3/busuanzi.pure.mini.js"></script>
          <span id="busuanzi_container_site_pv" style="display:none;">
            👀 Total Visits: <span id="busuanzi_value_site_pv" style="font-weight: bold; color: #475569;"></span>
          </span>
        </div>
        
        <div style="color: #94a3b8; font-size: 0.85em; margin-top: 2px;">
          © {{ site.time | date: "%Y" }} Yiqun Zhang. All rights reserved.<br>
          Last updated: {{ site.time | date: "%B %Y" }}.
        </div>
        
      </div>

      <div style="width: 100px; opacity: 0.9;"> 
        <script type="text/javascript" id="clstr_globe" src="//clustrmaps.com/globe.js?d=lPtt2sUwH1MwEnQW4pcHVaruKWdriQxF0N9KIeqgnws"></script>
      </div>

    </div>
  </div>
</div>

