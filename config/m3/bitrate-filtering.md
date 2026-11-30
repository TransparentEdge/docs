# Bitrate filtering

M3, our manifest manipulation solution, allows you to remove from a manifest the qualities that are outside a bitrate range. The player will only see, and therefore only request, the qualities you leave in the manifest.

To do this, we use our `TCDN-m3-bitrateRange` header, specifying the minimum and the maximum bitrate we want to keep.

The exact syntax for this header is as follows: _`<min>`_`,`_`<max>`_

Both values are mandatory, are expressed in bits per second and are inclusive. A valid value, for example, would be `1000000,5000000`, which keeps the qualities between 1 Mbps and 5 Mbps. If you only want to set a maximum, use `0` as the minimum.

For example, if we wanted to limit the streams of our domain `www.example.com` under the URL `/mobile/` to a maximum of 2.5 Mbps, we would simply need to deploy a [VCL](../vcl/) configuration similar to the following from the [dashboard](../../getting-started/dashboard/):

```vcl
# M3 - filter bitrate
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "^/mobile/.*\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-bitrateRange = "0,2500000";
            call m3_apply_pipeline;
        }
    }
}
```

The result depends on the format of the manifest:

* **HLS**: the variants and I-frame playlists of the master playlist whose `BANDWIDTH` is outside the range are removed. Media playlists are not modified.
* **DASH**: every `Representation` whose `bandwidth` is outside the range is removed. An `AdaptationSet` left without representations is removed as well.

{% hint style="warning" %}
In DASH the range applies to **all** the representations, including audio and subtitles, which usually have a much lower bitrate than video. A minimum above the bitrate of your audio tracks would leave the stream without audio, so in DASH we recommend using `0` as the minimum.
{% endhint %}

Make sure that at least one quality is inside the range: otherwise the resulting manifest will have no qualities and the stream will not play.
