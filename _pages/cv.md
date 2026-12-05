---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---
---
layout: archive
permalink: /cv/
title: "CV"
author_profile: true
---

{% assign cv_sections = "education,research,work-experience,skills,publications,co-curricular-activities" | split: "," %}

**Md. Mahbub Alam**  
MSc Student in Agricultural Biotechnology, Akdeniz University (Antalya, Türkiye)  
Email: [amahbub985@gmail.com](mailto:amahbub985@gmail.com) | Website: [amahbub985.github.io](https://amahbub985.github.io/)

---

{% for slug in cv_sections %}
  {% assign target_url = "/" | append: slug | append: "/" %}
  {% assign matched_page = site.pages | where: "url", target_url | first %}
  {% if matched_page %}
## [{{ matched_page.title }}]({{ matched_page.url | relative_url }})

{{ matched_page.content }}

---
  {% endif %}
{% endfor %}
