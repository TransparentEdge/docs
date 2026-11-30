# Adding subtitles

M3, our manifest manipulation solution, allows you to add a subtitle track to your streams dynamically and transparently, without repackaging your content.

To do this, we use two headers:

* `TCDN-m3-subtitles_url`: the URL of the subtitle file, in WebVTT (`.vtt`) format. It is mandatory.
* `TCDN-m3-subtitlesLang`: the language code of the subtitles, for example `es` or `en`. It is optional; if it is not specified, `en` is used.

The language code is also the name of the track that the player shows to the user.

For example, if we wanted to add Spanish subtitles to the stream `/live/master.m3u8` of our domain `www.example.com`, we would simply need to deploy a [VCL](../vcl/) configuration similar to the following from the [dashboard](../../getting-started/dashboard/):

```vcl
# M3 - subtitles
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "^/live/master\.m3u8(\?|$)") {
            set bereq.http.TCDN-m3-subtitles_url = "https://www.example.com/subs/live-es.vtt";
            set bereq.http.TCDN-m3-subtitlesLang = "es";
            call m3_apply_pipeline;
        }
    }
}
```

The result depends on the format of the manifest:

* **HLS**: a new `EXT-X-MEDIA` entry of type `SUBTITLES` is added and linked to every quality of the master playlist. If the manifest already has a subtitle group, the new track joins it.
* **DASH**: a new `AdaptationSet` of type `text/vtt` is added to every `Period`.

In HLS, subtitles belong to the master playlist (the one that lists the qualities). If the manifest is a media playlist (the one that lists the segments), M3 returns instead a master playlist with the subtitles and a single quality, which points to the same URL with the `m3-variant=1` parameter added. When the player requests that URL, it receives the original media playlist.

{% hint style="info" %}
If your stream has a master playlist, add the subtitles to it and not to its media playlists.
{% endhint %}

If you need several subtitle tracks, or a track name different from the language code, use a [custom pipeline](custom-pipeline.md#several-subtitle-tracks).
