# Configuration

This advanced implementation of WAF will protect your websites more effectively.

To activate the WAF, you just need to enable our `TCDN-WAF-Enabled` header.

For example, if you wanted to activate the WAF on your domain `mi-dominio.es`, you would simply deploy a [VCL](../../config/vcl/vcl-objects.md) configuration from the [dashboard](https://pulse.transparentedge.eu/login) similar to the following:

```c
# WAF avanzado
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
    }
}
```

The WAF inspects the requests that are sent to your origin; content served from the cache does not go through it. That is why the WAF is configured in `vcl_backend_fetch`, where request data is read and set with `bereq` instead of `req`.

{% hint style="info" %}
* The examples use `TCDN-Original-Request-Host` and `TCDN-Original-Request-URL`, which contain the host and the URL (including the query string) as requested by the client. Unlike `bereq.http.host` and `bereq.url`, they keep their value if your configuration changes the host or the URL before sending the request to the origin.
* Existing configurations that set these headers in `vcl_recv` are still valid.
{% endhint %}

## Conditional deactivation

If you want to deactivate the WAF under certain conditions, you can simply `unset` the previously assigned header.

For example, if you want to activate the WAF for your domain `mi-dominio.es` but exclude URLs that start `with /path/sin/waf/`, you can deploy a [VCL](../../config/vcl/) [configuration](../../getting-started/dashboard/provisioning/configuration.md) similar to the following from the control [dashboard:](../../getting-started/dashboard/)

```c
# WAF avanzado
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
        if (bereq.http.TCDN-Original-Request-URL ~ "^/path/sin/waf/") {
            unset bereq.http.TCDN-WAF-Enabled;
        }
    }
}

```

However, this is far from being the best option.

Instead, the WAF provides the header `TCDN-WAF-Set-SecRuleEngine`, which allows us to adjust the behavior of the rule engine. This header accepts three values:

* `#On:` This is the default behavior where the WAF takes necessary actions to block requests considered dangerous.
* `#Off:` Temporarily deactivates the WAF.
* `#DetectionOnly:` In this case, the WAF takes necessary actions to identify requests considered dangerous, but allows them to pass through the WAF. This behavior is useful for conducting preliminary testing to detect potential false positives and subsequently include any necessary exceptions if needed.

Thus, going back to the previous example, we just need to deploy a [VCL](../../config/vcl/) configuration similar to the following from the dashboard:

```javascript
 # WAF avanzado
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
        if (bereq.http.TCDN-Original-Request-URL ~ "^/path/sin/waf/") {
            set bereq.http.TCDN-WAF-Set-SecRuleEngine = "#Off";
        }
    }
}
```

## Including exceptions

If you notice that the WAF is considering certain requests as dangerous, even though they are perfectly valid, and you encounter false positives, you can include exceptions for such cases using the `TCDN-WAF-Allow-Rule-Exceptions` header.

Continuing with the previous example, if you observe that requests to URLs under `/path/completely/secure/` are being blocked by the WAF due to rule violations (`ruleID_1, ruleID_2, ruleID_3, ..., ruleID_n`), you can specify that these matches should be treated as exceptions. To do so, you can deploy the following [VCL](../../config/vcl/) [configuration](https://app.gitbook.com/s/dLlfX5hLpgfTCKcNCR8i/config) from the [dashboard](../../getting-started/dashboard/):

```c
# WAF avanzado
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
        if (bereq.http.TCDN-Original-Request-URL ~ "^/path/sin/waf/") {
            set bereq.http.TCDN-WAF-Set-SecRuleEngine = "#Off";
        }
        if (bereq.http.TCDN-Original-Request-URL ~ "^/path/completamente/seguro/") {
            set bereq.http.TCDN-WAF-Allow-Rule-Exceptions = "ruleID_1 ruleID_2 ruleID_3 ... ruleID_n";
        }
    }
}
```

## Paranoia level

The WAF rules are grouped into four paranoia levels. Higher levels add stricter rules: they detect more attacks, but also cause more false positives. Two headers control which levels are applied, with values from `#1` to `#4`:

* `TCDN-WAF-Set-ParanoiaLevel:` Rules up to this level can block requests. By default, `#1`.
* `TCDN-WAF-Set-DetectionParanoiaLevel:` Rules up to this level are evaluated and logged. Those above the blocking level never block. It only takes effect if `TCDN-WAF-Set-ParanoiaLevel` is also set; otherwise, the detection level is `#2`. If only `TCDN-WAF-Set-ParanoiaLevel` is set, the detection level is the same as the blocking level.

This lets you see the effect of a higher level before blocking with it. For example, to keep blocking with level 1 and log what level 3 would detect:

```c
# WAF paranoia level
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
        set bereq.http.TCDN-WAF-Set-ParanoiaLevel = "#1";
        set bereq.http.TCDN-WAF-Set-DetectionParanoiaLevel = "#3";
    }
}
```

Review the [WAF logs](../../guides/streaming-logs.md#consuming-waf-logs) and add the necessary [exceptions](configuration.md#including-exceptions) before raising `TCDN-WAF-Set-ParanoiaLevel`.

## JSON body inspection

By default, the WAF does not inspect the content of `application/json` request bodies. The `TCDN-WAF-Set-JsonBodyProcessor` header enables it, so that each field of the JSON is checked against the WAF rules like any other parameter. This header accepts two values:

* `#On:` Inspects JSON bodies and blocks the requests considered dangerous.
* `#DetectionOnly:` Inspects JSON bodies and logs the matches, but does not block.

{% hint style="warning" %}
With `#DetectionOnly`, requests with an `application/json` body are never blocked by the WAF, not even because of their URL or headers. Use it only temporarily, to detect false positives before switching to `#On`. Other requests are still blocked as usual.
{% endhint %}

We recommend starting with `#DetectionOnly`, reviewing the [WAF logs](../../guides/streaming-logs.md#consuming-waf-logs), adding the necessary [exceptions](configuration.md#including-exceptions) and then switching to `#On`:

```c
# JSON body inspection
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
        # Change to "#On" once the false positives have been reviewed
        set bereq.http.TCDN-WAF-Set-JsonBodyProcessor = "#DetectionOnly";
    }
}
```

You can also enable it only for part of the site, for example an API:

```c
# JSON body inspection for the API
sub vcl_backend_fetch {
    if (bereq.http.TCDN-Original-Request-Host == "www.mi-dominio.es") {
        set bereq.http.TCDN-WAF-Enabled = "true";
        if (bereq.http.TCDN-Original-Request-URL ~ "^/api/") {
            set bereq.http.TCDN-WAF-Set-JsonBodyProcessor = "#On";
        }
    }
}
```

Some considerations:

* The header has no effect if the WAF is not enabled for the request or if `TCDN-WAF-Set-SecRuleEngine` is `#Off`. If `TCDN-WAF-Set-SecRuleEngine` is `#DetectionOnly`, nothing is blocked, even with `#On`.
* With `#On`, JSON bodies with an excessive number of fields or nesting levels are blocked.
* Other JSON types, such as `application/vnd.api+json`, are always inspected, regardless of this header.

These are just small examples of very specific use cases. If you have any questions regarding how to integrate this functionality into your own domain, please don't hesitate to contact us at [help+cdn@transparentedge.eu](mailto:help+cdn@transparentedge.eu).
