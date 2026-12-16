# CAPTCHA

This function allows us to block requests made to our website by bots, ensuring that the traffic received comes from humans.

With this purpose in mind, CAPTCHAs (Completely Automated Public Turing test to tell Computers and Humans Apart) consist of small automated tests or challenges that can differentiate between human users and automated programs (bots). Specifically, the implementation of this function is based on the [reCAPTCHA](https://www.google.com/recaptcha/about/) solution offered by Google.

To show the CAPTCHA, call the `show_captcha` function from `vcl_recv`:

```c
# CAPTCHA for requests from outside Spain
sub vcl_recv {
    if (req.http.host == "www.mi-dominio.es" && req.http.geo_country_code != "ES") {
        call show_captcha;
    }
}
```

Visitors receive a page with the CAPTCHA and a `403` status code. When they solve it, the page reloads and they can continue browsing. If they fail, the page remains and asks them to try again.

## CAPTCHA duration

Once a visitor solves the CAPTCHA, it is not shown to them again for a period of time. To change that period, set the `tcdn:captcha-ttl` variable before the call. For example, to show the CAPTCHA again after 8 hours:

```c
# CAPTCHA valid for 8 hours
sub vcl_recv {
    if (req.http.host == "www.mi-dominio.es") {
        var.set_duration("tcdn:captcha-ttl", 8h);
        call show_captcha;
    }
}
```

## JavaScript challenge before the CAPTCHA

The `show_pow_captcha` function adds an automatic JavaScript challenge before the CAPTCHA, for pages that need more protection. Visitors only have to solve the CAPTCHA. It accepts the same `tcdn:captcha-ttl` variable:

```c
# JavaScript challenge and CAPTCHA on the login page
sub vcl_recv {
    if (req.http.host == "www.mi-dominio.es" && req.url ~ "^/login") {
        var.set_duration("tcdn:captcha-ttl", 1h);
        call show_pow_captcha;
    }
}
```

## Considerations

* The CAPTCHA is only shown on `GET` requests. Requests with other methods, such as `POST`, are rejected with a `403` if the visitor has not solved the CAPTCHA before. Show it on the page that contains the form, not only on the URL that receives it.
* Clients that are not browsers, such as mobile apps or API integrations, cannot solve the CAPTCHA. Exclude their URLs from the condition.
* The CAPTCHA is not shown to allow-listed IPs.

Of course, this is just a small example of a very specific use case. If you have any questions about how to integrate this functionality into your own domain, please don't hesitate to contact us at [soporte@transparentcdn.com](mailto:soporte@transparentcdn.com).
