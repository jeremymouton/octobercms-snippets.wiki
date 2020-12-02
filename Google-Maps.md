Renders a Google Map embed.

`partials/snippets/google-map.htm`

```
description = "Google Map component"

[viewBag]
snippetCode = "google-map"
snippetName = "Google Map"
snippetProperties[address][title] = "Address"
snippetProperties[address][type] = "string"
snippetProperties[address][default] = ""
snippetProperties[address][options][] = ""
snippetProperties[embed][title] = "or Embed URL"
snippetProperties[embed][type] = "string"
snippetProperties[embed][default] = ""
snippetProperties[embed][options][] = ""
==
<div class="embed-container">
  <iframe src="{{ address ? 'https://maps.google.com/maps?q=' ~ (address | url_encode) ~ '&output=embed' : embed }}" width="600" height="450" frameborder="0" allowfullscreen></iframe>
</div>

```