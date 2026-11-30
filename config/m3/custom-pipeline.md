# Custom pipeline

The `TCDN-m3-*` headers described in the previous sections cover the most common cases. For anything else, M3 allows you to write the operations directly in its native syntax, by means of the `TCDN-m3-pipeline` header.

A pipeline is a list of operations separated by `|`, which are applied in order. Each operation has a name and a list of arguments separated by `,`.

The exact syntax is as follows: _`<operation>`_`:`_`<arg>`_`=`_`<value>`_`[,`_`<arg>`_`=`_`<value>`_`][|`_`<operation>`_`:...]`

For example, if we wanted to remove the query string from every URL of the manifests of our domain `www.example.com`, we would simply need to deploy a [VCL](../vcl/) configuration similar to the following from the [dashboard](../../getting-started/dashboard/):

```vcl
# M3 - custom pipeline
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-pipeline = "query_string:action=clear";
            call m3_apply_pipeline;
        }
    }
}
```

The custom pipeline can be combined with the rest of the `TCDN-m3-*` headers. In that case, the operations of the custom pipeline are applied first.

## Available operations

### add\_subtitles

Adds a subtitle track. See [Adding subtitles](adding-subtitles.md).

| Argument | Required | Description                                                 |
| -------- | -------- | ----------------------------------------------------------- |
| `url`    | Yes      | URL of the VTT file.                                        |
| `lang`   | Yes      | Language code, e.g. `es`.                                   |
| `label`  | No       | Name of the track shown by the player. Defaults to `lang`.  |

### filter\_bitrate

Removes the qualities outside a bitrate range. See [Bitrate filtering](bitrate-filtering.md).

| Argument      | Required | Description                                 |
| ------------- | -------- | ------------------------------------------- |
| `br_in_range` | Yes      | Range in bits per second, as `<min>,<max>`. |

### set\_base\_url

Changes the URLs of the manifest. See [Base URL rewriting](base-url-rewriting.md).

| Argument      | Required | Description                                                         |
| ------------- | -------- | ------------------------------------------------------------------- |
| `base_url`    | No       | New base URL.                                                       |
| `regex`       | No       | Regular expression to search for in the URLs.                       |
| `replacement` | No       | Text that replaces what `regex` matches. Empty if not specified.    |
| `action`      | No       | `delete` removes the base URL.                                      |

One of `base_url`, `regex` or `action=delete` must be present:

* With `base_url`, absolute URLs get the scheme and hostname of the new base URL, and relative URLs are resolved against it. In DASH, if the manifest has no `BaseURL` element, one is added.
* With `regex`, the regular expression is replaced in every URL.
* With `action=delete`, the base URL is removed.

### query\_string

Modifies the query string of every URL of the manifest: segments, variants, I-frame playlists, audio and subtitle tracks and keys in HLS; `BaseURL`, `media`, `initialization` and `sourceURL` in DASH.

| Argument | Required              | Description                                                                               |
| -------- | --------------------- | ----------------------------------------------------------------------------------------- |
| `action` | Yes                   | `clear`, `remove` or `add`.                                                               |
| `name`   | For `remove` and `add` | Regular expression matching parameter names (`remove`) or name of the parameter (`add`). |
| `value`  | No                    | Value of the parameter for `add`. Empty if not specified.                                 |

* `clear` removes the whole query string.
* `remove` removes the parameters whose name matches the regular expression.
* `add` adds the parameter, or replaces its value if it already exists.

## Examples

### Several subtitle tracks

```vcl
# M3 - several subtitle tracks
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "^/live/master\.m3u8(\?|$)") {
            set bereq.http.TCDN-m3-pipeline = "add_subtitles:lang=es,label=Castellano,url=https://www.example.com/subs/es.vtt|add_subtitles:lang=en,label=English,url=https://www.example.com/subs/en.vtt";
            call m3_apply_pipeline;
        }
    }
}
```

### Set a fixed base URL

```vcl
# M3 - fixed base URL
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-pipeline = "set_base_url:base_url=https://www.example.com/video/";
            call m3_apply_pipeline;
        }
    }
}
```

### Remove tokens and tag every URL

Removes the `token` and `sig` parameters from every URL of the manifest and adds `cdn=edge` to all of them.

```vcl
# M3 - query string
sub vcl_backend_fetch {
    if (bereq.http.host == "www.example.com") {
        if (bereq.url ~ "\.(m3u8|mpd)(\?|$)") {
            set bereq.http.TCDN-m3-pipeline = "query_string:action=remove,name=^(token|sig)$|query_string:action=add,name=cdn,value=edge";
            call m3_apply_pipeline;
        }
    }
}
```

{% hint style="warning" %}
An unknown operation or an invalid argument makes M3 return a `400` error instead of the manifest, so test your pipeline on a single URL before applying it to the whole site.
{% endhint %}
