Get the current page's subpages. 

Displays the parent's subpages if none are found for the current page.

```
{% set parent = page %}
{% set children = parent.getChildren() %}
{% if children is empty %}
{% set parent = page.getParent() %}
{% set children = parent.getChildren() %}
{% endif %}

{% if children %}
<ul>
  {% for child in children %}
  <li class="{{ child.url == this.page.url ? 'is-active' : null }}">
    <a href="{{ child.url }}">{{ child.title }}</a>
  </li>
  {% endfor %}
</ul>
{% endif %}
```