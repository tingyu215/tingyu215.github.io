---
layout: profile
title: "Publications"
permalink: /publications/
author_profile: true
profile_layout: true
---

{% if site.author.googlescholar %}
You can find my up-to-date publication list on [Google Scholar]({{ site.author.googlescholar }}).
{% endif %}

{% assign publication_years = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for year in publication_years %}
<section class="publication-year">
  <h2 class="publication-year__heading" id="year-{{ year.name }}"><span>{{ year.name }}</span></h2>
{% for publication in year.items %}
{% include publication.html publication=publication %}
{% endfor %}
</section>
{% endfor %}

<p class="publication-note">* Equal contribution</p>
