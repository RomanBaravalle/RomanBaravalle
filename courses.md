---
layout: default
title: Courses
permalink: /courses/
description: Courses by Dr. Roman Baravalle on computational methods for biotech and neuroscience, starting with Digital Twins in Biotech.
tags:
  - Digital twins
  - Biotech
  - Computational neuroscience
  - Courses
---

<div class="section">
  <div class="container">
    <h2 style="font-size: 2.5rem; color: var(--secondary); margin-bottom: 20px;">Courses</h2>
    <p class="fold-lead">Practical courses to help scientists keep up with the methods that are changing biotech, and start building their own.</p>

    <div class="grid-3" style="margin-top: 40px;">
      {% assign courses = site.pages | where: "course", true | sort: "order" %}
      {% for course in courses %}
      <div class="card">
        <p class="tags">{{ course.status }}</p>
        <h3>{{ course.title }}</h3>
        <p>{{ course.summary }}</p>
        <a href="{{ course.url | relative_url }}" style="color:var(--primary); font-weight:bold; margin-top:15px; display:inline-block;">Learn more &rarr;</a>
      </div>
      {% endfor %}
    </div>
  </div>
</div>

<div class="section bg-offset">
  <div class="container">
    {% include mailing-list.html text="Get an email when a new course opens for enrollment. No spam, just a heads-up when there’s news." %}
  </div>
</div>
