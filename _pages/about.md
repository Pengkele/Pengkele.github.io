---
title: "Yuming Peng (Sebastian Peng)"
permalink: /
layout: single
author_profile: true
---

I am a PhD researcher at **Beihang University** and a **Senior R&D Engineer at X-MAGTECH**. My work focuses on cryogen-free magnetoencephalography (OPM-MEG), from acquisition software and signal-processing algorithms to clinical and research applications.

My research combines MEG, EEG, SEEG, and MRI to investigate epileptogenic sources and brain networks, with broader interests in functional mapping and the clinical translation of neuroimaging technology.

I serve as a peer reviewer for *BMC Public Health*.

## Research interests

- **OPM-MEG systems:** acquisition software, sensor configurations, simulation, and system evaluation.
- **Brain signals and networks:** source imaging, electrophysiological analysis, and multimodal neuroimaging.
- **Clinical translation:** epilepsy evaluation, functional mapping, and practical neuroimaging workflows.

You can find my [publications]({{ '/publications/' | relative_url }}), [professional experience]({{ '/experience/' | relative_url }}), [conference contributions]({{ '/conferences/' | relative_url }}), and [curriculum vitae]({{ '/cv/' | relative_url }}) on this website.

{% assign forthcoming = site.data.publications | where: "category", "manuscripts" | where_exp: "paper", "paper.status" %}
{% if forthcoming.size > 0 %}
## Forthcoming journal articles

<ul>
{% for paper in forthcoming %}
  <li><a href="{{ paper.url | relative_url }}">{{ paper.title }}</a> · <em>{{ paper.venue }}</em> · {{ paper.status }}</li>
{% endfor %}
</ul>
{% endif %}

## Selected publications

{% include publication-list.html selected=true %}

[View all publications]({{ '/publications/' | relative_url }})

## Recent conference abstract

My colleagues and I used OPM-MEG to study working memory in patients with glioma. Our [conference abstract](https://doi.org/10.1093/neuonc/noag189.897) appeared in the November 2026 supplement of *Neuro-Oncology*.
