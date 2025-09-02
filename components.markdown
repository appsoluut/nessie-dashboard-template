---
layout: page
title: Components
permalink: /components/
---

{% for component in site.components %}
<h2>
<a href="{{ component.url }}">
{{ component.title }}
</a>
</h2>
{% endfor %}