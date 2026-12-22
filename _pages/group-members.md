---
layout: page
title: "Group Members"
permalink: /group-members/
---

<section class="member-section member-pi-section">
  <div class="members-section-heading">
    <h2>Principal Investigator</h2>
    <p>Group leadership and research directions.</p>
  </div>

  <div class="pi-member-grid">
  {% for member in site.data.members.pi %}
    {% assign member_photo = member.photo %}
    {% case member.profile %}
      {% when "https://mujsh.github.io/xyz_CHANGE/members/yuqiang-zhang/" %}{% assign member_photo = "/assets/img/members/Yuqiangzhang.jpg" %}
    {% endcase %}
    <div class="card member-card pi-member-card">
      {% if member_photo and member_photo != "" %}
        {% if member.profile and member.profile != "" %}
          <a class="member-photo-link" href="{{ member.profile }}">
        {% endif %}
        {% if member_photo contains '://' %}
          <img class="member-photo" src="{{ member_photo }}" alt="{{ member.name }}">
        {% else %}
          <img class="member-photo" src="{{ member_photo | relative_url }}" alt="{{ member.name }}">
        {% endif %}
        {% if member.profile and member.profile != "" %}</a>{% endif %}
      {% else %}
        <div class="avatar">{{ member.initials }}</div>
      {% endif %}
      <div class="member-card-body">
        <h3>{% if member.profile and member.profile != "" %}<a href="{{ member.profile }}">{{ member.name }}</a>{% else %}{{ member.name }}{% endif %}</h3>
        <div class="meta">{{ member.role }}</div>
        {% if member.email and member.email != "" %}<p><a href="mailto:{{ member.email }}">{{ member.email }}</a></p>{% endif %}
        {% if member.interests %}
        <p class="member-tags">
          {% for interest in member.interests %}
            <span class="badge">{{ interest }}</span>
          {% endfor %}
        </p>
        {% endif %}
      </div>
    </div>
  {% endfor %}
  </div>
</section>

<section class="member-section current-member-section">
  <div class="members-section-heading">
    <h2>Current Members</h2>
    <p>Researchers and students currently working in the group.</p>
  </div>

  <div class="members-card-grid">
  {% for member in site.data.members.current %}
    {% assign member_photo = member.photo %}
    {% case member.profile %}
      {% when "https://mujsh.github.io/xyz_CHANGE/members/zhuyi-wang/" %}{% assign member_photo = "/assets/img/members/zhuyiwang.jpg" %}
      {% when "https://mujsh.github.io/xyz_CHANGE/members/bin-luo/" %}{% assign member_photo = "/assets/img/members/binluo.jpg" %}
      {% when "https://mujsh.github.io/xyz_CHANGE/members/zhaoqi-gao/" %}{% assign member_photo = "/assets/img/members/gzq.jpg" %}
      {% when "https://mujsh.github.io/xyz_CHANGE/members/qionghui-zhou/" %}{% assign member_photo = "/assets/img/members/zqh.jpg" %}
      {% when "https://mujsh.github.io/xyz_CHANGE/members/chengwen-niu/" %}{% assign member_photo = "/assets/img/members/ncw.jpg" %}
    {% endcase %}
    <div class="card member-card current-member-card">
      {% if member_photo and member_photo != "" %}
        {% if member.profile and member.profile != "" %}
          <a class="member-photo-link" href="{{ member.profile }}">
        {% endif %}
        {% if member_photo contains '://' %}
          <img class="member-photo" src="{{ member_photo }}" alt="{{ member.name }}">
        {% else %}
          <img class="member-photo" src="{{ member_photo | relative_url }}" alt="{{ member.name }}"{% if member.photo_position %} style="object-position: {{ member.photo_position | escape }};"{% endif %}>
        {% endif %}
        {% if member.profile and member.profile != "" %}</a>{% endif %}
      {% else %}
        <div class="avatar">{{ member.initials }}</div>
      {% endif %}
      <div class="member-card-body">
        <h3>{% if member.profile and member.profile != "" %}<a href="{{ member.profile }}">{{ member.name }}</a>{% else %}{{ member.name }}{% endif %}</h3>
        <div class="meta">{{ member.role }}</div>
        {% if member.email and member.email != "" %}<p><a href="mailto:{{ member.email }}">{{ member.email }}</a></p>{% endif %}
        {% if member.interests %}
        <p class="member-tags">
          {% for interest in member.interests %}
            <span class="badge">{{ interest }}</span>
          {% endfor %}
        </p>
        {% endif %}
      </div>
    </div>
  {% endfor %}
  </div>
</section>

<section class="member-section alumni-member-section">
  <div class="members-section-heading">
    <h2>Alumni</h2>
    <p>Former group members and their current positions.</p>
  </div>

  <div class="alumni-card-grid">
  {% for member in site.data.members.alumni %}
    <div class="alumni-card">
      <h3>
        {% if member.profile and member.profile != "" %}<a href="{{ member.profile }}">{{ member.name }}{% if member.name_zh and member.name_zh != "" %} | {{ member.name_zh }}{% endif %}</a>{% else %}{{ member.name }}{% if member.name_zh and member.name_zh != "" %} | {{ member.name_zh }}{% endif %}{% endif %}
      </h3>
      {% if member.email and member.email != "" %}
        {% if member.email contains '@' %}
          <p class="alumni-email"><a href="mailto:{{ member.email }}">{{ member.email }}</a></p>
        {% else %}
          <p class="alumni-email">{{ member.email }}</p>
        {% endif %}
      {% endif %}
      <p class="meta">{{ member.role }}</p>
      {% if member.now %}<p class="alumni-now">Now: {{ member.now }}</p>{% endif %}
    </div>
  {% endfor %}
  </div>
</section>
