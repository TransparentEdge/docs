# Network ACLs

Network ACLs enable fine-grained control per client IP address. Leveraging Network ACLs you can create lists to block offending IP addresses or allow certain IP addresses in a protected domain or URL.

### Use case <a href="#use-cases" id="use-cases"></a>

* Offices that restrict access to administrative domains
* Blocking bad actors directly on the edge
* Preventing web scraping from certain IP addresses
* Exempting trusted IP addresses from the WAF, Bot Mitigation, challenges and blocks ([allow list](../../getting-started/dashboard/provisioning/network-acls.md#exempt-trusted-ips-from-security-features))

### Create and manage Network ACLs <a href="#create-and-manage-network-acls" id="create-and-manage-network-acls"></a>

Login into the [pulse](https://pulse.transparentedge.eu/login) and look for the "**IP Lists**" button section in the left side panel.

This section allows you to create, delete and modify network ACL lists.

### Use a list <a href="#use-a-list" id="use-a-list"></a>

A list has no effect on its own. Use it in one of these ways:

* In your VCL configuration, to block IPs, restrict access to listed IPs, or exempt trusted IPs from the security features. See [Network ACLs in Provisioning](../../getting-started/dashboard/provisioning/network-acls.md).
* In an [Easy setup](../easy-setup.md) rule, with the "is in" or "is not in" operator.

{% content-ref url="initial-configuration.md" %}
[initial-configuration.md](initial-configuration.md)
{% endcontent-ref %}

{% content-ref url="auto-generated-lists.md" %}
[auto-generated-lists.md](auto-generated-lists.md)
{% endcontent-ref %}

{% content-ref url="manage-lists-via-api.md" %}
[manage-lists-via-api.md](manage-lists-via-api.md)
{% endcontent-ref %}
