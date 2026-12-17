---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

# About Me

Hi! I'm Yang Liu, a PhD candidate in the School of Computer Science and Technology at the [University of Chinese Academy of Sciences](https://www.ucas.edu.cn/). I am advised by Prof. [Qingming Huang](https://qmhuang-ucas.github.io/) (IEEE Fellow) and Prof. [Qianqian Xu](https://qianqianxu010.github.io/) (Institute of Computing Technology, Chinese Academy of Sciences). I received my B.E. in Software Engineering from [Harbin Institute of Technology](https://www.hit.edu.cn/) in 2023.

My research interests include world models, video representations learning, and self-supervised learning. I have authored or co-authored 10 papers in top-tier international journals and conferences, including TPAMI, NeurIPS, ICLR, CVPR and ACM Multimedia. If you are interested in my research, please email me at [{{ site.author.email }}](mailto:{{ site.author.email }}).

<div lang="zh-CN" markdown="1">

柳洋（邮箱：[{{ site.author.email }}](mailto:{{ site.author.email }})），[中国科学院大学](https://www.ucas.edu.cn/)博士研究生（导师：[黄庆明教授](https://qmhuang-ucas.github.io/)），本科毕业于[哈尔滨工业大学](https://www.hit.edu.cn/)。研究方向为世界模型、视频表征学习和自监督学习。

- 在 TPAMI、NeurIPS、ICLR、CVPR、ACM Multimedia 等 CCF-A 类期刊和会议发表10篇论文，获 ACM Multimedia 2024 最佳论文荣誉提名奖、CVPR 国际竞赛冠军 2 项
- 入选中国科协青年科技人才培育工程博士生专项
- 曾获得博士研究生国家奖学金、中国科学院院长优秀奖、北京市三好学生等荣誉奖项
- 担任T-MM、ICML、NeurIPS、ICLR、CVPR等 CCF-A 类期刊/会议审稿人，被评为 NeurIPS Top 审稿人

</div>

# 🔥 News

<div class="news-scroll" role="region" aria-labelledby="-news" tabindex="0" markdown="1">

- *2026.12*: Two papers have been accepted by **ICLR 2027**. 🎉🎉
- *2026.12*: I released [Awesome-PhysVideoRep](https://github.com/yafeng19/Awesome-PhysVideoRep), a collection of papers and tools for our [survey on physics-guided video representation learning](https://www.preprints.org/manuscript/202612.1242). Follow and star ⭐ the repository. 🎉
- *2026.11*: One paper has been accepted by **TPAMI**. 🎉🎉🎉
- *2026.09*: One paper has been accepted by **NeurIPS 2026**. 🎉🎉
- *2026.02*: Two papers have been accepted by **CVPR 2026**. 🎉🎉
- *2025.09*: One paper has been accepted by **NeurIPS 2025**. 🎉🎉
- *2025.06*: Our team won first place in two **CVPR 2025** challenges. 🎉🎉
- *2025.02*: One paper has been accepted by **CVPR 2025**. 🎉🎉
- *2024.10*: Our **ACM Multimedia 2024** paper received an **Honourable Mention Award**. 🎉🎉🎉
- *2024.07*: Our **ACM Multimedia 2024** paper was selected for an oral presentation. 🎉🎉

</div>

# 📝 Publications

{% include home-publications.html %}

# 🏆 Competitions

### Physics-IQ × Perception Test Challenge @ ICCV 2025, 3rd Place (Team MR-CAS)

**Yang Liu**, Xilin Zhao, Peisong Wen, Siran Dai, Qingming Huang<br>
We used feedback from a vision-language model to improve the physical consistency of generated videos.<br>
**Our approach also drew interest from NVIDIA and Google DeepMind.** 
{: .competition-description}

[Challenge](https://physics-iq.github.io/workshop/physics-iq-challenge.html) [Technical report](https://arxiv.org/abs/2511.20280) [Slides]({{ '/resources/ICCV_PhyIQ_talk.pdf' | relative_url }})
{: .competition-links role="group" aria-label="Physics-IQ resources"}

### AVA 3D Human Motion Generation Challenge @ CVPR 2025, 1st Place (Team MR-CAS)

**Yang Liu**, Qianqian Xu, Peisong Wen, Siran Dai, Qingming Huang<br>
We predicted the motion of blind and low-vision pedestrians from their past movements and a text description.
{: .competition-description}

[Challenge](https://accessibility-cv.github.io/#challenges) [Slides]({{ '/resources/CVPR2025_AVA_Talk.pdf' | relative_url }})
{: .competition-links role="group" aria-label="AVA resources"}

### CVDD Cell Line Transferability Challenge @ CVPR 2025, 1st Place

Siran Dai, Qianqian Xu, Peisong Wen, **Yang Liu**, Qingming Huang<br>
We trained SSLProfiler to recognize the effects of molecular perturbations across cell lines from microscopy images.
{: .competition-description}

[Challenge](https://cvdd-cvpr25.github.io/challenge.html) [Technical report](https://arxiv.org/abs/2506.14265v1)
{: .competition-links role="group" aria-label="CVDD resources"}

### Roboflow-20VL Few-Shot Object Detection Challenge @ CVPR 2026, In-Context Prompting Track, 2nd Place (Team MR UCAS)

Chenhao Zhou, Qianqian Xu, Minye Lei, Yihang Huang, Peisong Wen, Siran Dai, **Yang Liu**, Qingming Huang<br>
We used a few examples to tailor prompts to each domain, then asked a vision-language model to check the predicted object classes and bounding boxes.
{: .competition-description}

[Challenge](https://www.neeharperi.com/VPLOW26-Foundational-FSOD-Challenge#in-context-prompting-track-runner-up) [Technical report](https://www.neeharperi.com/files/mr_ucas_techreport_cvprw26.pdf) [Code](https://github.com/Chou2021/training-free-fsod)
{: .competition-links role="group" aria-label="Roboflow-20VL resources"}

# 🏅 Honors and Awards
### Research Awards
- *2026.10*: **China Association for Science and Technology (CAST) Young Scientific and Technological Talent Development Program** (Doctoral Students) (中国科协青年科技人才培育工程-博士生专项).
- *2026.10*: NeurIPS 2026 Top Reviewer. (NeurIPS Top 审稿人) [\[Website\]](https://neurips.cc/Conferences/2026/ProgramCommittee).
- *2025.11*: Outstanding Presentation Award at the University of Chinese Academy of Sciences 2025 Graduate Academic Forum. (中国科学院大学2025年研究生学术论坛优秀报告) [\[Website\]](https://cnic.cas.cn/yjsjy/pygl/202511/t20251119_8014065.html)
- *2025.10*: Outstanding report on 2025 China Journal of Image and Graphics Graduate Student Academic Salon. (中国图象图形学报研究生学术沙龙杰出报告) [\[Website\]](https://mp.weixin.qq.com/s/6-cKZ01YnX3ASSqN_8q2XQ)
- *2024.12*: Excellent Poster on Young Scientists Conference of CSIG 2024. (中国图像图形学会青科会优秀墙报) [\[Website\]](http://youth.csig.org.cn/CSIG2024/index.html#/announcement/2024-12-21-success).
- *2024.10*: ACM MultiMedia 2024 Honourable Mention Award. (<font color='red'>ACM MultiMedia 2024 最佳论文荣誉提名奖</font>) [\[Website\]](https://2024.acmmm.org/awards).


### Honorary Prizes
- *2026.05*: Excellent Student Leader‌ of UCAS. (优秀学生干部)
- *2026.01*: Excellent Students of Beijing. (北京市三好学生)
- *2025.12*: National Scholarship for Doctoral Students. (博士研究生国家奖学金)
- *2025.05*: President of Chinese Academy of Sciences Excellence Award. (中国科学院院长优秀奖)
- *2025.05*: Pacemaker to Merit Student of UCAS. (三好学生标兵)
- *2023.07*: Excellent Graduates of Shandong Province. (山东省优秀毕业生)
- *2023.05*: Excellent Students of Shandong Province. (山东省优秀学生)
- *2023.04*: The 21st Top Ten Undergraduates of HIT. (哈工大威海十佳大学生)
- *2020.12*: National Scholarship for Undergraduates. (本科生国家奖学金)

# 💬 Invited Talks
- *2025.11*: Talk on University of Chinese Academy of Sciences 2025 Graduate Academic Forum. [\[Website\]](https://cnic.cas.cn/yjsjy/pygl/202511/t20251119_8014065.html)
- *2025.10*: Talk on third-place solution for ICCV 2025 Physics-IQ × Perception Test Challenge. [\[Slides\]](https://github.com/yafeng19/yafeng19.github.io/tree/master/resources/ICCV_PhyIQ_talk.pdf)
- *2025.10*: Talk on 2025 China Journal of Image and Graphics Graduate Student Academic Salon. [\[Website\]](https://mp.weixin.qq.com/s/6-cKZ01YnX3ASSqN_8q2XQ)
- *2025.06*: Talk on first-place solution for CVPR 2025 AVA Challenge of 3D Human Motion Generation Track. [\[Slides\]](https://github.com/yafeng19/yafeng19.github.io/tree/master/resources/CVPR2025_AVA_Talk.pdf)
- *2024.12*: Talk on Young Scientists Conference of CSIG 2024. [\[Poster\]](https://github.com/yafeng19/yafeng19.github.io/tree/master/resources/CSIG2024_Poster.pdf)
- *2024.10*: Oral presentation of ACM MultiMedia 2024. [\[Slides\]](https://github.com/yafeng19/yafeng19.github.io/tree/master/resources/ACMMM2024_Oral.pdf)

# 📖 Academic Services
### Journal
- IEEE Transactions on Multimedia (IEEE T-MM): Reviewer
- IEEE Transactions on Circuits and Systems for Video Technology (IEEE T-CSVT): Reviewer
- Multimedia Systems: Reviewer
- Artificial Intelligence In Medicine: Reviewer

### Conference
- ICML: Reviewer (2027)
- ICLR: Reviewer (2027)
- NeurIPS: Reviewer (2026)
- CVPR: Reviewer (2026)
- ECCV: Reviewer (2026)
- ACM MultiMedia: Reviewer (2024)


# 🎓 Educations
<div class='school-box'>
<div><img src='images/ucas.jpg' alt="sym" width="80"></div>
<div class='school-box-text' markdown="1">
2023.09 - Now, **Ph.D. Student**.<br>
School of Computer Science and Technology.<br>
University of Chinese Academy of Sciences (UCAS), Beijing.
</div>
</div>

<div class='school-box'>
<div><img src='images/hit.png' alt="sym" width="80"></div>
<div class='school-box-text' markdown="1">
2019.09 - 2023.06, **Undergraduate**.<br>
School of Computer Science and Technology.<br>
Harbin Institute of Technology (HIT), Weihai.
</div>
</div>


<!--


# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China.
-->

<!--
How to update
1. run `jekyll serve -l -H localhost` in bash
2. git add .
3. git commit -m "xxx"
4. git push origin master
-->
