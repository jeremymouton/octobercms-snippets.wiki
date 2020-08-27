Renders a picture tag with webp support and responsive options. Depends on the [Smart Image Resizer plugin](https://github.com/aspendigital/oc-resizer-plugin).

`partials/picture-tag.htm`

```twig
{#
 # Renders a picture tag with webp and retina image support
 # Depends on the Smart Image Resizer plugin https://github.com/aspendigital/oc-resizer-plugin
 #
 # Options:
 #   image      // string !required
 #   width      // int (0)
 #   height     // int (0)
 #   upscale    // bool (false)
 #   mode       // string ("auto")
 #   flatten    // bool (false)
 #   background // array ([0,0,0])
 #   quality    // int (95)
 #   class      // string
 #   alt        // string
 #   attributes // string
 #   responsive // array
 #}
{% set options = {
  'upscale': upscale ?: false,
  'mode': mode ?: 'auto',
  'flatten': flatten ?: false,
  'background': background ?: [0,0,0],
  'quality': quality ?: 95,
} %}
{% set width = width|default(0) %}
{% set height = height|default(0) %}
{% set ext = (image.extension ?: (image | split('.') | last)) | lower %}

{% if image %}
{% if ext in ['jpg','jpeg','png','gif'] %}
<picture>
  {% for size in responsive %}
  <source
    srcset="{{ (size.image ?: image) | smart_resize(size.width, size.height, (size.options ?: options)|merge({ 'extension': 'webp' })) }} 1x,
            {{ (size.image ?: image) | smart_resize((size.width * 2), (size.height * 2), (size.options ?: options)|merge({ 'extension': 'webp' })) }} 2x"
    type="image/webp"
    media="{{ size.media }}"
  >
  <source
    srcset="{{ (size.image ?: image) | smart_resize(size.width, size.height, options) }} 1x,
            {{ (size.image ?: image) | smart_resize((size.width * 2), (size.height * 2), (size.options ?: options)) }} 2x"
    type="image/{{ ext == 'jpg' ? 'jpeg' : ext }}"
    media="{{ size.media }}"
  >
  {% endfor %}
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

Responsive sizes:
```
{%
  partial 'picture-tag'
  image=item.image
  width=1920
  alt=item.title
  class="custom-class"
  responsive=[
    {
      media: '(max-width: 575px)',
      image: item.image_mobile ?: item.image,
      width: 576,
      height: 647,
      options: {
        mode: 'crop',
        upscale: true
      }
    },
    {
      media: '(min-width: 576px) and (max-width: 767px)',
      width: 768,
      height: 0,
    },
    {
      media: '(min-width: 768px) and (max-width: 991px)',
      width: 992,
      height: 0,
    },
    {
      media: '(min-width: 992px) and (max-width: 1199px)',
      width: 1200,
      height: 0,
    },
    {
      media: '(min-width: 1200px)',
      width: 1920,
      height: 0,
    }
  ]
%}
```