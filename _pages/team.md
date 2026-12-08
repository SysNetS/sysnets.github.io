---
title: "SysNetS Lab - Team"
layout: gridlay
excerpt: "SysNetS Lab: Team members"
sitemap: true
permalink: /team/
---

# Group Members

 **We are  looking for new PhD, Master, and Bachelor's students to join the team** [(see openings)]({{ site.url }}{{ site.baseurl }}/vacancies) **!**


<!-- See team in action: [Lab Pictures]({{ site.url }}{{ site.baseurl }}/pictures)! -->

<!-- ## Staff -->
# At UTD
{% assign number_printed = 0 %}
{% for member in site.data.team_members_utd %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
  <img src="{{ site.url }}{{ site.baseurl }}/images/teampic/{{ member.photo }}" class="img-responsive" width="140px" style="float: left" />
  <h4>{{ member.name }}</h4>
  <i>{{ member.info }} {% if member.link %}<b>[<a href="{{member.link}}" target="_blank">Homepage</a>]</b>{% endif %} {% if member.cv %}<b>[<a href="{{ site.url }}{{ site.baseurl }}/docs/{{ member.cv }}" target="_blank">CV</a>]</b>{% endif %}
  <br>email: {{ member.email }}</i>

  {% if member.number_rec > 0 %}
  <b>Research Areas:</b>
  {% endif %}

  <ul style="overflow: hidden">

  {% if member.number_rec == 1 %}
  <li> {{ member.interest1 }} </li>
  {% endif %}

  {% if member.number_rec == 2 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  {% endif %}

  {% if member.number_rec == 3 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  <li> {{ member.interest3 }} </li>
  {% endif %}

  {% if member.number_rec == 4 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  <li> {{ member.interest3 }} </li>
  <li> {{ member.interest4 }} </li>
  {% endif %}

  {% if member.number_rec == 5 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  <li> {{ member.interest3 }} </li>
  <li> {{ member.interest4 }} </li>
  <li> {{ member.interest5 }} </li>
  {% endif %}
  </ul>

  <ul style="overflow: hidden">
  {% if member.number_educ > 0 %}
  <b>Education</b>
  {% endif %}

  {% if member.number_educ == 1 %}
  <li> {{ member.education1 }} </li>
  {% endif %}

  {% if member.number_educ == 2 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  {% endif %}

  {% if member.number_educ == 3 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  {% endif %}

  {% if member.number_educ == 4 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  {% endif %}

  {% if member.number_educ == 5 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  <li> {{ member.education5 }} </li>
  {% endif %}

  </ul>
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}












# At Purdue
{% assign number_printed = 0 %}
{% for member in site.data.team_members_purdue %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
  <img src="{{ site.url }}{{ site.baseurl }}/images/teampic/{{ member.photo }}" class="img-responsive" width="140px" style="float: left" />
  <h4>{{ member.name }}</h4>
  <i>{{ member.info }} {% if member.link %}<b>[<a href="{{member.link}}" target="_blank">Homepage</a>]</b>{% endif %} {% if member.cv %}<b>[<a href="{{ site.url }}{{ site.baseurl }}/docs/{{ member.cv }}" target="_blank">CV</a>]</b>{% endif %}
  <br>email: {{ member.email }}</i>

  {% if member.number_rec > 0 %}
  <b>Research Areas:</b>
  {% endif %}

  <ul style="overflow: hidden">

  {% if member.number_rec == 1 %}
  <li> {{ member.interest1 }} </li>
  {% endif %}

  {% if member.number_rec == 2 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  {% endif %}

  {% if member.number_rec == 3 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  <li> {{ member.interest3 }} </li>
  {% endif %}

  {% if member.number_rec == 4 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  <li> {{ member.interest3 }} </li>
  <li> {{ member.interest4 }} </li>
  {% endif %}

  {% if member.number_rec == 5 %}
  <li> {{ member.interest1 }} </li>
  <li> {{ member.interest2 }} </li>
  <li> {{ member.interest3 }} </li>
  <li> {{ member.interest4 }} </li>
  <li> {{ member.interest5 }} </li>
  {% endif %}
  </ul>

  <ul style="overflow: hidden">
  {% if member.number_educ > 0 %}
  <b>Education</b>
  {% endif %}

  {% if member.number_educ == 1 %}
  <li> {{ member.education1 }} </li>
  {% endif %}

  {% if member.number_educ == 2 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  {% endif %}

  {% if member.number_educ == 3 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  {% endif %}

  {% if member.number_educ == 4 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  {% endif %}

  {% if member.number_educ == 5 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  <li> {{ member.education5 }} </li>
  {% endif %}

  </ul>
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}








# Alumni

+ Zilin Shen (Fall 2023 - Fall 2026), Ph.D. Student, Purdue University

  Research: Wi-Fi and Network Protocol Security

  Author of WCDCAnalyzer <a href="/docs/WCDCAnalyzer.pdf" target="_blank">[NDSS 2026]</a> and Wi-Fi Verification <a href="/docs/asiaccs_2024_WiFi-Verification.pdf" target="_blank">[ASIACCS 2024]</a>



+ Yiwei Zhang (Fall 2023 - Fall 2026), Ph.D. Student, Purdue University

  Research: Secure Federated Learning for 5G

  Author of Secure Aggregation for Federated Learning in 5G <a href="https://arxiv.org/pdf/2505.07148" target="_blank">[WiSec 2025]</a>



+ Sharika Kumar (Spring 2023 - Fall 2024), Ph.D. Student, Ohio State University

  Research: Vehicular Networks Security

  Author of  Name Management Protocol Paper <a href="https://www.ndss-symposium.org/ndss-paper/auto-draft-466/" target="_blank">[VehicleSec 2024]</a> 



+ Benjamin Nelson Bond (Spring 2023 - Fall 2023), Ph.D. Student, Purdue University

  Research: System security
















# Thesis Committees

+ Tahmid Siddiqui (2026), Ph.D. Dissertation

+ Hasnat Jamil Bhuiyan (2026), Ph.D. Dissertation

+ Akib Jawad Ononto (2026), Ph.D. Dissertation

+ Avilash Sarthak Rath (2026), Ph.D. Dissertation

+ Arnab Dev (2026), Undergraduate Thesis



<!-- ## Other Student Members -->
<!-- <div class="row"> -->

<!-- <div class="col-sm-4 clearfix"> -->
<!-- <h4>Master's Students</h4> -->
<!-- {% for member in site.data.msc %} -->
<!-- {{ member.name }} -->
<!-- {% endfor %} -->
<!-- </div> -->

<!-- <div class="col-sm-4 clearfix"> -->
<!-- <h4>Bachelor's Students</h4> -->
<!-- {% for member in site.data.bsc %} -->
<!-- {{ member.name }} -->
<!-- {% endfor %} -->
<!-- </div> -->

<!-- </div> -->

<!-- ## Former BSc/ MSc students -->
<!-- <div class="row"> -->

<!-- <div class="col-sm-4 clearfix"> -->
<!-- <h4>Master students</h4> -->
<!-- {% for member in site.data.alumni_msc %} -->
<!-- {{ member.name }} -->
<!-- {% endfor %} ->
<!-- </div> -->

<!-- <div class="col-sm-4 clearfix">
<h4>Bachelor Students</h4>
{% for member in site.data.alumni_bsc %}
{{ member.name }}
{% endfor %}
</div> -->

<!-- </div> -->

<!-- ## Administrative Support
<a href="mailto:rajahasnainanwar@arizona.edu">Raja Hasnain Anwar</a> is helping us (and other groups) with administration. -->
