Renders a YouTube video embed based on the video ID.

`partials/snippets/youtube-embed.htm`

```
description = "YouTube embed component"

[viewBag]
snippetCode = "youtube-embed"
snippetName = "YouTube Embed"
snippetProperties[embed][title] = "YouTube Video ID"
snippetProperties[embed][type] = "string"
snippetProperties[embed][description] = 'Use the video ID instead of the YouTube URL. To find the video ID: Right click the embedded video player to present a menu, Select the "Stats for nerds" option in the menu, Note the "Video ID" property.'
snippetProperties[embed][default] = ""
snippetProperties[embed][options][] = ""
snippetProperties[autoplay][title] = "Autoplay?"
snippetProperties[autoplay][description] = "Autoplays the video on page load."
snippetProperties[autoplay][type] = "checkbox"
snippetProperties[autoplay][default] = ""
snippetProperties[autoplay][options][] = ""
snippetProperties[hideRecommended][title] = "Hide recommended?"
snippetProperties[hideRecommended][description] = "Hides YouTube's video recommendations at the end of the video."
snippetProperties[hideRecommended][type] = "checkbox"
snippetProperties[hideRecommended][default] = ""
snippetProperties[hideRecommended][options][] = ""
==
{% if embed %}
<div class="embed-container">
  <div id="youtube-video-{{ embed }}" data-autoplay="{{ autoplay }}" data-hide-recommended="{{ hideRecommended }}"></div>
</div>

{% put scripts %}
<script>
  var tag = document.createElement('script');
  tag.src = 'https://www.youtube.com/iframe_api';
  var firstScriptTag = document.getElementsByTagName('script')[0];
  firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);

  var player;
  var autoplay = $('#youtube-video-{{ embed }}').data('autoplay');
  var hideRecommended = $('#youtube-video-{{ embed }}').data('hide-recommended');

  function playVideo(player) {
    player.playVideo();
  }

  function stopVideo(player) {
    player.stopVideo();
  }

  function onPlayerReady(e) {
    if (autoplay) {
      playVideo(e.target);
    }
  }

  function onPlayerStateChange(e) {
    if (hideRecommended && e.data === 0) {
      stopVideo(player);
    }
  }

  function onYouTubeIframeAPIReady() {
    player = new YT.Player('youtube-video-{{ embed }}', {
      height: '390',
      width: '640',
      videoId: '{{ embed }}',
      events: {
        'onReady': onPlayerReady,
        'onStateChange': onPlayerStateChange
      }
    });
  }
</script>
{% endput %}
{% endif %}
```