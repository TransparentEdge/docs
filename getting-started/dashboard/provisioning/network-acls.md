# Network ACLs

{% hint style="info" %}
You can check more about how to configure a Network ACL [here](../../../config/network-access-control-list/)
{% endhint %}

## How to use a Network ACL in Auto Provisioning

First, take note of the name of the Network ACL as used in VCL: `acl_c<company_id>_<list_name>`. For example, the list `mylist` of the company with ID `4` is `acl_c4_mylist`.

Now, create a new VCL configuration cloning the last one.

Modify and adapt one of the below examples for your use case.

### Deny list example

```perl
# Deny list example
sub vcl_recv {
    if (req.http.host == "www.mydomain.com") { # any required condition to trigger the ACL check
        if (aclplus.match(client.ip, network_acl.get("acl_c4_mydenylist", "none"))) {
            # Any action is allowed here, for this example we block the request
            call deny_request;
        }
    }
}
```

Use the following conditional to combine multiple deny lists together:

```perl
if (aclplus.match(client.ip, network_acl.get("acl_c4_deny1", "none"))
        || aclplus.match(client.ip, network_acl.get("acl_c4_deny2", "none"))
   ) {
    # Block the request if the IP is present in any ACL
    call deny_request;
}
```

{% hint style="info" %}
`deny_request` does not block IPs exempted from the security features, such as [global whitelists](../../../security/global-whitelists.md) or IPs in your own [allow list](#exempt-trusted-ips-from-security-features). Use `force_deny_request` to block them too. See [Callable Functions](../../../config/vcl/callable-functions.md#deny-request).
{% endhint %}

### Restrict access example

Here we just inverted the condition, so only the IPs present in the ACL are accepted. This is useful, for example, to restrict an administrative domain to your offices.

```perl
# Restrict access example (we just inverted the condition, notice the '!')
sub vcl_recv {
    if (req.http.host == "www.mydomain.com") { # any required condition to trigger the ACL check
        if (!aclplus.match(client.ip, network_acl.get("acl_c4_myallowlist", "none"))) {
            # Any action is allowed here, for this example we block the request (if the IP doesn't match the ACL)
            call deny_request;
        }
    }
}
```

Use the following conditional to combine multiple lists together:

```perl
if (!aclplus.match(client.ip, network_acl.get("acl_c4_allow1", "none"))
        && !aclplus.match(client.ip, network_acl.get("acl_c4_allow2", "none"))
   ) {
    # Block the request if the IP is not present in any of the ACLs
    call deny_request;
}
```

### Exempt trusted IPs from security features

To create an allow list of trusted IPs, such as your offices, monitoring systems or partners, mark their requests with `tcdn-whitelisted-ip`:

```perl
sub vcl_recv {
    if (aclplus.match(client.ip, network_acl.get("acl_c4_trusted", "none"))) {
        var.set("tcdn-whitelisted-ip", "true");
    }
}
```

Requests from IPs in the list then skip:

* [WAF](../../../security/waf/) blocking: the WAF still inspects the request, in detection-only mode, but doesn't block it.
* [Bot Mitigation](../../../security/bot-management.md).
* [Under Attack mode](../../../security/under-attack-mode.md).
* CAPTCHA and JS Challenge, including those of the [Anomaly Detection reactions](../../../security/anomaly-detection/automatic-reactions.md).
* Blocks made with `deny_request`, including IPs blocked by Anomaly Detection reactions or with the "Block this IP" button (see [Auto generated lists](../../../config/network-access-control-list/auto-generated-lists.md)).

{% hint style="warning" %}
* Set it at the beginning of `vcl_recv`: protections called earlier in your VCL configuration, or in [Easy setup](../../../config/easy-setup.md) rules, are not skipped.
* `force_deny_request` still blocks the request.
* The Anti-DDoS system runs before your VCL configuration and is not skipped.
* Bot Mitigation still applies to AI crawlers if its AI crawler flags are configured. See [Bot Mitigation](../../../security/bot-management.md).
{% endhint %}
