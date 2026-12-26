---
layout: archive
title: "Experience"
excerpt: "Work experience, education and skills of Li-Yun (James) Wang, PhD."
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

[Download my resume (PDF)]({{ site.author.resume | relative_url }}){: .more}

{% for job in site.data.experience %}
<section class="job">
  <h2 class="job__role">{{ job.role }}</h2>
  <p class="job__meta"><strong>{{ job.org }}</strong>, {{ job.place }} <span class="job__dates">{{ job.dates }}</span></p>
  <ul>{% for p in job.points %}<li>{{ p | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>{% endfor %}</ul>
</section>
{% endfor %}

## Education
{: .section}

<ul class="career">
<li><span class="career__org">Portland State University</span><span class="career__role">PhD, Computer Science</span><span class="career__dates">2016 – 2024</span></li>
<li><span class="career__org">Portland State University</span><span class="career__role">MS, Computer Science</span><span class="career__dates">2015 – 2017</span></li>
<li><span class="career__org">Fu Jen Catholic University</span><span class="career__role">MS, Computer Science</span><span class="career__dates">2010 – 2012</span></li>
<li><span class="career__org">Fu Jen Catholic University</span><span class="career__role">BS, Computer Science</span><span class="career__dates">2006 – 2010</span></li>
</ul>

## Skills
{: .section}

- **Areas:** computer vision, object detection, medical imaging, generative models, vision-language models, model compression, time-series modeling
- **Languages:** Python, C/C++, SQL, Shell, MATLAB, Java, JavaScript
- **Machine learning:** PyTorch, TensorFlow, scikit-learn, NumPy, ONNX
- **Vision and video:** OpenCV, FFmpeg, CVAT
- **Data and infrastructure:** Docker, AWS, Kafka, PySpark, MongoDB, Kubernetes, Git

## Leadership and service
{: .section}

- **Google Developer Student Club Lead, Portland State University** (Aug 2020 – Jun 2021). Set up and managed the core team, ran technical events and workshops, and connected students with real-world projects.
- **Open source developer, Critigen** (Jun 2018 – Dec 2018). Built a Map Quality Measure tool in Python that summarizes OpenStreetMap errors as a heat map, using a k-d tree-like structure to choose the grid size.

## Honors
{: .section}

- Dean’s Awards
- Computer Society Scholarship
- Phi Tau Phi Scholastic Honor Society

## Certifications and languages
{: .section}

- **Certification:** Generative Adversarial Networks (GANs) Specialization, comprising Build Basic GANs, Build Better GANs and Apply GANs
- **Languages:** Taiwanese and Mandarin (native or bilingual), English (professional working)
