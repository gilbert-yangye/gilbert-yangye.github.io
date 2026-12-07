---
title: People
permalink: /people/
---

{% assign people_sorted = site.people | sort: 'joined' %}
{% assign role_array = "pi|gradstudent" | split: "|" %}

{% for role in role_array %}

{% assign people_in_role = people_sorted | where: 'position', role %}

<!-- Skip section if there's nobody -->
{% if people_in_role.size == 0 %}
  {% continue %}
{% endif %}

<div class="pos_header">
{% if role == 'pi' %}
<h3>Principal Investigator</h3>
{% elsif role == 'gradstudent' %}
<h3>Graduate Students</h3>
{% endif %}
</div>

<div class="content list people">
  {% for profile in people_in_role %}
      <div class="list-item-people{% if role == 'pi' %} list-item-people--pi{% endif %}">
        <p class="list-post-title">
          {% if profile.avatar %}
            <a href="{{ site.baseurl }}{{ profile.url }}"><img class="profile-thumbnail" src="{{site.baseurl}}/images/people/{{profile.avatar}}" alt="{{ profile.name }}"></a>
          {% else %}
            <a href="{{ site.baseurl }}{{ profile.url }}"><img class="profile-thumbnail" src="{{site.baseurl}}/images/people/placeholder.svg" alt="{{ profile.name }} (photo coming soon)"></a>
          {% endif %}
          <a class="name" href="{{ site.baseurl }}{{ profile.url }}">{{ profile.name }}</a>
          {% if profile.role_title %}<span class="people-role">{{ profile.role_title }}</span>{% endif %}
        </p>
      </div>
  {% endfor %}
</div>

{% endfor %}

{% if site.data.ms_students.size > 0 %}
<div class="pos_header">
<h3>Master's Students</h3>
</div>
<ul class="ms-students">
  {%- for name in site.data.ms_students %}
  <li>{{ name }}</li>
  {%- endfor %}
</ul>
{% endif %}
