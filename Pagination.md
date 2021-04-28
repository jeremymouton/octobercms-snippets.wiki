Update blog pagination to display range instead of entire page count.

```
Prev ... 3 4 5 6 7 8 9 ... Next
```

```
{% if posts.lastPage > 1 %}
<ul class="pagination">
  {% if posts.currentPage > 1 %}
  <li>
    <a href="{{ this.page.baseFileName | page({ (pageParam): (posts.currentPage-1) }) }}">&larr; Prev</a>
  </li>
  {% endif %}

  {# Pagination ranges #}
  {% set visiblePageCount = 3 %}
  {% set pagination = {
    'minCount': visiblePageCount * 2 + 1,
    'range': {
      'low': (posts.currentPage - visiblePageCount) > 1 ? (posts.currentPage - visiblePageCount) : 1,
      'high': (posts.currentPage + visiblePageCount) < posts.lastPage ? (posts.currentPage + visiblePageCount) : posts.lastPage,
    },
    'hasLowRange': (posts.currentPage - visiblePageCount) > 1,
    'hasHighRange': (posts.currentPage + visiblePageCount) < posts.lastPage,
  } %}

  {% if pagination['hasLowRange'] %}
  <li>
    <span>...</span>
  </li>
  {% endif %}

  {% for page in ((posts.currentPage + visiblePageCount) > posts.lastPage ? (posts.lastPage - pagination['minCount'] + 1) : (pagination['range']['low']))..(posts.currentPage < visiblePageCount ? pagination['minCount'] : (pagination['range']['high'])) %}
  <li class="{{ posts.currentPage == page ? 'active' : null }}">
    <a href="{{ this.page.baseFileName | page({ (pageParam): page }) }}">{{ page }}</a>
  </li>
  {% endfor %}

  {% if pagination['hasHighRange'] %}
  <li>
    <span>...</span>
  </li>
  {% endif %}

  {% if posts.lastPage > posts.currentPage %}
  <li>
    <a href="{{ this.page.baseFileName | page({ (pageParam): (posts.currentPage+1) }) }}">Next &rarr;</a>
  </li>
  {% endif %}
</ul>
{% endif %}
```