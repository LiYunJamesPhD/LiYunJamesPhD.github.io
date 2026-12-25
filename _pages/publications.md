---
layout: archive
title: "Publications"
excerpt: "Papers by Li-Yun (James) Wang on computer vision, model compression, image restoration, adversarial robustness and video systems."
permalink: /publications/
author_profile: true
---

Research papers in computer vision and machine learning, newest first. Citation counts are on [Google Scholar]({{ site.author.googlescholar }}).

{% assign by_year = site.publications | sort: "date" | reverse | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for y in by_year %}
<section class="pubs">
<h2 class="pubs__year">{{ y.name }}</h2>
{% for post in y.items %}{% include publication-item.html post=post %}{% endfor %}
</section>
{% endfor %}
