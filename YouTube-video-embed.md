```
description = "YouTube video component"

[viewBag]
snippetCode = "youtube-video"
snippetName = "YouTube Video"
snippetProperties[embed][title] = "YouTube Video ID"
snippetProperties[embed][type] = "string"
snippetProperties[embed][default] = ""
snippetProperties[embed][options][] = ""
snippetProperties[autoplay][title] = "Autoplay?"
snippetProperties[autoplay][type] = "checkbox"
snippetProperties[autoplay][default] = ""
snippetProperties[autoplay][options][] = ""
snippetProperties[hideRecommended][title] = "Hide recommended?"
snippetProperties[hideRecommended][type] = "checkbox"
snippetProperties[hideRecommended][default] = ""
snippetProperties[hideRecommended][options][] = ""
==
<div class="embed-container">
  <div
    id="youtube-video-{{ embed }}"
    data-autoplay="{{ autoplay }}"
    data-hide-recommended="{{ hideRecommended }}"
    data-youtube-video-id="{{ embed }}"
  ></div>
</div>

{% put scripts %}
<script>
  var youtubeVideos = [];
  var youtubeScriptId = 'youtube-api';
  var youtubeScript = document.getElementById(youtubeScriptId);

  if (youtubeScript === null) {
    var tag = document.createElement('script');
    var firstScript = document.getElementsByTagName('script')[0];

    tag.src = 'https://www.youtube.com/iframe_api';
    tag.id = youtubeScriptId;
    firstScript.parentNode.insertBefore(tag, firstScript);
  }

  function onYouTubeIframeAPIReady() {
    var players = $('[id^="youtube-video-"]');

    //Loop through each div found
    players.each(function(index) {
      let youtubeVideoId = $(this).data('youtube-video-id');
      let autoplay = $(this).data('autoplay');
      let hideRecommended = $(this).data('hide-recommended');

      youtubeVideos[index] = new YT.Player('youtube-video-' + youtubeVideoId, {
        height: '390',
        width: '640',
        videoId: youtubeVideoId,
        events: {
          'onReady': function(e) {
            if (autoplay) {
              e.target.playVideo();
            }
          },
          'onStateChange': function(e) {
            if (hideRecommended && e.data === 0) {
              e.target.stopVideo();
            }
          }
        }
      });
    });
  }
</script>
{% endput %}
```