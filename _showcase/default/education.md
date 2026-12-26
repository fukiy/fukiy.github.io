---
show: false
lang: en
width: 6
date: 2020-01-12 00:01:00 +0800
---
<div class="m-4">
    <h5>Education</h5>
    <ul class="list-unstyled mb-1">
        {% for item in site.data.profile.education %}
        <li class="media mb-1">
            <img src="{{ item.logo | relative_url }}" alt="{{ item.name_en | default: item.name }}" style="width: 18px;" class="mr-1 mt-1">
            <div class="media-body">
                <div>{{ item.name_en | default: item.name }}</div>
                <div class="small">{{ item.dept_en | default: item.dept }}</div>
                <div class="small d-flex">
                    <div>{{ item.position_en | default: item.position }}</div>
                    <div class="mt-auto ml-auto no-break"><em>{{ item.date_en | default: item.date }}</em></div>
                </div>
            </div>
        </li>
        {% endfor %}
    </ul>
</div>
