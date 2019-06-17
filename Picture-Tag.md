## Picture Tag

`partials/picture-tag.htm`

```twig
{#
 # Renders a picture tag with webp and retina image support
 # Depends on the Smart Resizer plugin https://github.com/aspendigital/oc-resizer-plugin
 #
 # Options:
 #   image      // string !required
 #   width      // int (0)
 #   height     // int (0)
 #   upscale    // bool (false)
 #   mode       // string ("auto")
 #   flatten    // bool (false)
 #   quality    // int (95)
 #   class      // string
 #   alt        // string
 #   attributes // string
 #
 #}
{% set options = {
  'upscale': upscale ?: false,
  'mode': mode ?: 'auto',
  'flatten': flatten ?: false,
  'quality': quality ?: 95,
} %}
{% set height = height|default(0) %}
{% set width = width|default(0) %}
{% set ext = image.extension ? image.extension : (image | split('.') | last) %}
{% if image %}
{% if ext in ['jpg','jpeg','png','gif'] %}
<picture>
  <source
    srcset="{{ image | smart_resize(width, height, options|merge({ 'extension': 'webp' })) }} 1x,
            {{ image | smart_resize((width * 2), (height * 2), options|merge({ 'extension': 'webp' })) }} 2x"
    type="image/webp"
  >
  <source
    srcset="{{ image | smart_resize(width, height, options) }} 1x,
            {{ image | smart_resize((width * 2), (height * 2), options) }} 2x"
    type="image/{{ ext == 'jpg' ? 'jpeg' : ext }}"
  >
  <img
    class="{{ class }}"
    src="{{ image | smart_resize(width, height, options) }}"
    srcset="{{ image | smart_resize(width, height, options) }} 1x,
            {{ image | smart_resize((width * 2), (height * 2), options) }} 2x"
    alt="{{ alt }}"
    width="{{ width != 0 ? width }}"
    {{ attributes }}
  >
</picture>
{% else %}
<img
  class="{{ class }}"
  src="{{ image | media }}"
  alt="{{ alt }}"
  width="{{ width != 0 ? width }}"
  {{ attributes }}
>
{% endif %}
{% endif %}
```


## Usage

```twig
{%
  partial 'picture-tag'
  image=item.image
  width=500
  height=350
  mode="crop"
  alt=item.title
  class="custom-class"
%}
```