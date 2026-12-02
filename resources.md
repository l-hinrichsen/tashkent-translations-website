
---
layout: default
title: The Resources
---
{% include nav.html %}

<h2>Project Resources</h2>

<p>Sources, readings, and tools that helped with this project.</p>

<div role="group" aria-label="Filter resources by category">

  <button type="button" data-filter="all" aria-pressed="true">All</button>

  {% assign cats = site.data.resources | map: "category" | uniq | sort %}

  {% for c in cats %}
    <button type="button"
            data-filter="{{ c | slugify }}"
            aria-pressed="false">{{ c }}</button>
  {% endfor %}

</div>

<hr>

<ul style="list-style:none; padding-left:0;">

  {% for r in site.data.resources %}

    <li class="resource"
        data-category="{{ r.category | slugify }}"
        style="margin-bottom:25px;">

      <h3>
        {% if r.url and r.url != "" %}
          <a href="{{ r.url }}" target="_blank" rel="noopener noreferrer">
            {{ r.title }}
          </a>
        {% else %}
          {{ r.title }}
        {% endif %}
      </h3>

      <p>
        <strong>Category:</strong> {{ r.category }} |
        <strong>Place:</strong> {{ r.place }}
      </p>

      <p>{{ r.note }}</p>

      <small>Added by {{ r.added_by }}</small>

    </li>

  {% endfor %}

</ul>

<script>
(function () {
  function initializeFilters() {

    var buttons = document.querySelectorAll("[data-filter]");
    var items = document.querySelectorAll(".resource");

    buttons.forEach(function (btn) {
      btn.addEventListener("click", function () {

        var wanted = btn.getAttribute("data-filter");

        buttons.forEach(function (b) {
          b.setAttribute("aria-pressed", b === btn ? "true" : "false");
        });

        items.forEach(function (item) {
          var category = item.getAttribute("data-category");
          var show = wanted === "all" || category === wanted;
          item.hidden = !show;
        });

      });
    });
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", initializeFilters);
  } else {
    initializeFilters();
  }
})();
</script>
