Renders a Static Pages Content block based on the filename. 

`partials/snippets/content.htm`
```
description = "Content component"

[viewBag]
snippetCode = "content"
snippetName = "Content"
snippetProperties[filename][title] = "Content (filename.htm)"
snippetProperties[filename][type] = "string"
snippetProperties[filename][default] = ".htm"
snippetProperties[filename][options][] = ""
==
<div class="oc-wysiwyg">
  {% content filename %}
</div>

```