Renders a button.

`partials/snippets/button.htm`

```twig
description = "Button component"

[viewBag]
snippetCode = "button"
snippetName = "Button"
snippetProperties[label][title] = "Button Label"
snippetProperties[label][type] = "string"
snippetProperties[label][default] = ""
snippetProperties[label][options][] = ""
snippetProperties[url][title] = "Button URL"
snippetProperties[url][type] = "string"
snippetProperties[url][default] = ""
snippetProperties[url][options][] = ""
snippetProperties[type][title] = "Button Type"
snippetProperties[type][type] = "dropdown"
snippetProperties[type][default] = ""
snippetProperties[type][options][primary] =  "Primary"
snippetProperties[type][options][secondary] =  "Secondary"
snippetProperties[type][options][link] =  "Link"
snippetProperties[size][title] = "Button Size"
snippetProperties[size][type] = "dropdown"
snippetProperties[size][default] = ""
snippetProperties[size][options][default] = "Default"
snippetProperties[size][options][small] = "Small"
snippetProperties[size][options][large] = "Large"
snippetProperties[align][title] = "Alignment"
snippetProperties[align][type] = "dropdown"
snippetProperties[align][default] = ""
snippetProperties[align][options][auto] = "Auto"
snippetProperties[align][options][left] = "Left"
snippetProperties[align][options][center] = "Center"
snippetProperties[align][options][right] = "Right"
snippetProperties[isExternal][title] = "Open in new window?"
snippetProperties[isExternal][type] = "checkbox"
snippetProperties[isExternal][default] = ""
snippetProperties[isExternal][options][] = ""
snippetProperties[attributes][title] = "Additional attributes"
snippetProperties[attributes][type] = "string"
snippetProperties[attributes][default] = ""
snippetProperties[attributes][options][] = ""
==
<p class="{{ align != 'auto' ? ('u-align-' ~ align) }}">
  <a
    class="
      button
      {{ (type and type != 'default') ? ('button--' ~ type) }}
      {{ (size and size != 'default') ? ('button--' ~ size) }}
    "
    href="{{ url }}"
    {{ isExternal ? 'target="_blank"' }}
    {{ html_clean(attributes) }}
  >
    {{ label | raw }}
  </a>
</p>
```