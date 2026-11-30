# Base URL rewriting

M3, our manifest manipulation solution, allows you to change the URLs that a manifest points to. This is useful, for example, when your packager writes the hostname of the origin in the manifest and you want the segments to be requested through the CDN.

There are two operations available: rewriting the URLs with a regular expression, and removing the base URL.

## Rewriting the URLs

To do this, we use two headers, both mandatory:

* `TCDN-m3-baseURLFrom`: a regular expression that is searched for in every URL of the manifest.
* `TCDN-m3-baseURLTo`: the text that replaces what the regular expression matches. Captured groups can be referenced with `\1`, `\2`...

For example, if the manifests of our domain `www.example.com` pointed to `https://origin.example.com` and we wanted them to point to `https://www.example.com`, we would simply need to deploy a [VCL](../vcl/) configuration similar to the following from the [dashboard](../../getting-started/dashboard/):

```vcl
# M3 - rewrite base URL
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-baseURLFrom = "^https://origin\.example\.com";
            set bereq.http.TCDN-m3-baseURLTo = "https://www.example.com";
            call m3_apply_pipeline;
        }
    }
}
```

The URLs affected depend on the format of the manifest:

* **HLS**: the URLs of segments, variants and I-frame playlists.
* **DASH**: the `BaseURL` elements and the `media`, `initialization` and `sourceURL` attributes.

## Removing the base URL

To do this, we use our `TCDN-m3-delete_baseurl` header with any value, for example `1`.

```vcl
# M3 - delete base URL
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-delete_baseurl = "1";
            call m3_apply_pipeline;
        }
    }
}
```

The result depends on the format of the manifest:

* **HLS**: the absolute URLs of segments, variants and I-frame playlists lose their scheme and hostname (`https://origin.example.com/video/seg1.ts` becomes `/video/seg1.ts`), so the player requests them to the same domain that served the manifest.
* **DASH**: all the `BaseURL` elements are removed, so the URLs are resolved relative to the URL of the manifest.

If you prefer to set a fixed base URL instead of using a regular expression, use a [custom pipeline](custom-pipeline.md#set-a-fixed-base-url).
