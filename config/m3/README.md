---
description: Modify your HLS and DASH manifests on the fly, at the edge.
---

# M3

M3 is our video manifest manipulation solution. It allows you to modify your [HLS](../../getting-started/faq/glossary/hls-http-live-streaming.md) (`.m3u8`) and [DASH](../../getting-started/faq/glossary/dash.md) (`.mpd`) manifests dynamically and transparently, without touching your origin or your packager.

With M3 you can:

* [Add subtitles](adding-subtitles.md) to a stream.
* [Filter the available qualities](bitrate-filtering.md) by bitrate.
* [Rewrite or remove the base URL](base-url-rewriting.md) of segments and playlists.
* Add, remove or clear query string parameters, by means of a [custom pipeline](custom-pipeline.md).

The format of the manifest is detected automatically, so the same configuration works for both HLS and DASH.

## How does it work?

M3 is configured from your [VCL](../vcl/) configuration, in the `vcl_backend_fetch` function, in two steps:

1. Set one or more `TCDN-m3-*` headers describing the operations you want.
2. Call the `m3_apply_pipeline` subroutine.

When a manifest is not in the cache, M3 requests the original manifest, applies the operations and returns the modified manifest, which is delivered to the user and stored in the cache as any other object.

M3 requests the original manifest through the CDN itself: same host and URL the user requested, with the header `X-TCDN-m3-Req: 1`. That request follows the normal flow of your site, including the [Mid-Tier](../../getting-started/faq/architecture/cache-layers.md) if it is enabled, and the original manifest is cached separately from the modified one, so M3 only works on cache misses.

For example, if we wanted to remove from the manifests of our domain `www.example.com` all the qualities above 5 Mbps, we would simply need to deploy a configuration similar to the following from the [dashboard](../../getting-started/dashboard/):

```vcl
# M3 - filter bitrate
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-bitrateRange = "0,5000000";
            call m3_apply_pipeline;
        }
    }
}
```

## Available operations

| Operation                                         | Headers                                           | Value                                                 |
| ------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| [Add subtitles](adding-subtitles.md)              | `TCDN-m3-subtitles_url`, `TCDN-m3-subtitlesLang`  | URL of the VTT file and language code (default `en`)  |
| [Filter bitrate](bitrate-filtering.md)            | `TCDN-m3-bitrateRange`                            | `<min>,<max>` in bits per second                      |
| [Rewrite the base URL](base-url-rewriting.md)     | `TCDN-m3-baseURLFrom`, `TCDN-m3-baseURLTo`        | Regular expression and its replacement                |
| [Remove the base URL](base-url-rewriting.md)      | `TCDN-m3-delete_baseurl`                          | Any value, e.g. `1`                                   |
| [Custom pipeline](custom-pipeline.md)             | `TCDN-m3-pipeline`                                | Operations in M3 native syntax                        |

You can combine several operations in the same request: set all the headers you need and call `m3_apply_pipeline` once. They are always applied in this order: custom pipeline, subtitles, base URL removal, base URL rewriting and bitrate filtering.

```vcl
# M3 - subtitles + bitrate
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "^/live/.*\.m3u8(\?|$)") {
            set bereq.http.TCDN-m3-subtitles_url = "https://www.example.com/subs/es.vtt";
            set bereq.http.TCDN-m3-subtitlesLang = "es";
            set bereq.http.TCDN-m3-bitrateRange = "500000,5000000";
            call m3_apply_pipeline;
        }
    }
}
```

If no `TCDN-m3-*` header is set, `m3_apply_pipeline` does nothing and the manifest is requested to your origin as usual.

## Things to consider

* M3 only makes sense for manifests. Always restrict your condition to the `.m3u8` and `.mpd` URLs you want to modify, never to segments.
* M3 requests the original manifest through the same URL the user requested, without the cookies or headers of the user. The manifest must be reachable that way.
* The modified manifest is cached under the URL of the request. If you apply different operations to the same URL depending on the user (country, device...), remember that the [cache key](../../getting-started/faq/glossary/cache-key.md) must reflect it.
* A cache miss of the modified manifest shows up as two requests in your logs and statistics: the one from the user (a MISS) and the one from M3 for the original manifest, which is a HIT or a MISS depending on whether the original is already cached.
* When `m3_apply_pipeline` sends a request to M3, the Mid-Tier is automatically disabled for that request. If your site has it enabled you do not need to change anything: the original manifest still goes through it.
* If the manifest cannot be parsed, or an operation receives an invalid value, a `400` error is returned instead of the manifest.

Obviously, these are just small examples of very specific use cases. If you have any questions regarding how to integrate this functionality into your own domain, please don't hesitate to contact us at the email address [help+cdn@transparentedge.eu](mailto:help+cdn@transparentedge.eu).
