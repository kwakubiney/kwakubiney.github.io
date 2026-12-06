---
# the default layout is 'page'
title: Writing
icon: fas fa-briefcase
order: 3
---

{% assign work_posts = site.posts | sort: "date" | reverse %}

{% if work_posts.size > 0 %}
<ul class="posts">
  {% for post in work_posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %Y" }}</time>
    </li>
  {% endfor %}
</ul>
{% else %}
<p>No posts yet.</p>
{% endif %}
