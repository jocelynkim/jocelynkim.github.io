---
layout: blog
title: blog
---
<h1>Blogpost Archive ({{ site.posts | size }})</h1>
<!---
fix height, view scrollbar, and bottom bar display
-->
<div class="scrollbox scrollbox--big">
  <u2>
    {% for post in site.posts %}
      ✦ <falselink>{{ post.date | date: '%Y/%m/%d' }}</falselink> - <a href="{{ post.url }}"><reallink>{{ post.title }}</reallink></a> - {{ post.description | strip_html }}
      <br>
    {% endfor %}
  </u2>
</div>
<br>