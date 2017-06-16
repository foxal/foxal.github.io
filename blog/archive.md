---
title: Archive
layout: page
#http://sarathlal.com/monthly-archive-jekyll-without-plugin/
---

>Use [Atom feed]({{site.baseurl}}/atom.xml) to access all posts.

<div class="tags-expo">
<div class="tags-expo-section">
{% for post in site.posts %}
  {% capture month %}{{ post.date | date: '%m%Y' }}{% endcapture %}
  {% capture nmonth %}{{ post.next.date | date: '%m%Y' }}{% endcapture %}
  {% if month != nmonth %}
    <h3>{{ post.date | date: '%B %Y' }}</h3>
  {% endif %}
  <ul class="tags-expo-posts">
    <a class="post-title" href="{{ site.baseurl }}{{ post.url }}">
      <li>
      {{ post.title | truncatewords: 6, "..."}} <small class="post-date">{{ post.date | date_to_string }}</small>
      </li>
    </a>
  </ul>
{% endfor %}
</div>
</div>
