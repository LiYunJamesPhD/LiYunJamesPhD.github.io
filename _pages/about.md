---
layout: archive
permalink: /
title: "Machine learning for medical imaging and computer vision"
excerpt: "Li-Yun (James) Wang, PhD, is a machine learning engineer at Tiposi working on medical imaging, computer vision and multimodal learning."
author_profile: true
classes: home
redirect_from:
  - /about/
  - /about.html
---

I’m a machine learning engineer at **Tiposi**, where I build deep learning models that detect stroke from time-series signals and reconstruct brain images from microwave measurements.
{: .lead}

I earned my PhD in Computer Science from Portland State University in 2024. My [doctoral research](/publication/2024-dissertation) produced a portable computer vision tool for rapidly prototyping vision-based software. Along the way I interned at Apple, HP and Samsung Research America, working on video coding, camera-based heart rate monitoring and large-scale audio data pipelines.

My interests are generative models (GANs and diffusion models), efficient deep networks through pruning, quantization and distillation, and multimodal learning. I welcome conversations about industry collaborations, research opportunities and AI engineering roles in computer vision and multimodal machine learning.

## Current work

- **Stroke detection.** A transformer-based network that reaches over 85% recall with a false alarm rate below 20% on highly imbalanced clinical data.
- **Microwave-to-MRI synthesis.** A two-stage generative framework that improves PSNR by 5–6 dB over baselines.
- **3D brain mask generation.** A model that recovers 3D brain masks from time-series signals with 94% Dice and 89% IoU.

## Selected publications

{% assign selected = site.publications | where: "selected", true | sort: "date" | reverse %}
<div class="pubs">
{% for post in selected %}{% include publication-item.html post=post %}{% endfor %}
</div>

[All publications]({{ '/publications/' | relative_url }}){: .more}

## Experience

<ul class="career">
{% for job in site.data.experience %}{% if job.home %}<li><span class="career__org">{{ job.org }}</span><span class="career__role">{{ job.role }}</span><span class="career__dates">{{ job.dates }}</span></li>{% endif %}{% endfor %}
</ul>

[Full experience and education]({{ '/cv/' | relative_url }}){: .more}
