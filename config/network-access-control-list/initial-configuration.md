# Initial configuration

Adding IPs to a list is simple and intuitive using our [dashboard](https://pulse.transparentedge.eu/login).

First we must go to the "**IP Lists**" section in the left side panel, then click on the "**New IP List**" button, to create a new list.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-11-03 a las 13.13.27.png" alt=""><figcaption><p>"<strong>IP Lists</strong>" section</p></figcaption></figure>

### Creating a list

Now we need to complete the list information:

* Name of the list
* The "Active" button indicates whether the list is currently in use or not
* Description to easily identify the list
* Services that will be associated with this list

#### Add IPs / Networks to the list

There are 2 ways of adding IPs to the list:

* **Basic mode**: Add IP / Network with an optional description and TTL
* **Advanced mode**: Paste several IPs at the same time from your files or include the IPs separated by line breaks

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-11-03 a las 13.14.38.png" alt=""><figcaption><p>Creating Network ACL</p></figcaption></figure>

### Using the list

In your VCL configuration, refer to the list as `acl_c<company_id>_<list_name>`. For example, the list `mylist` of the company with ID `4` is `acl_c4_mylist`. See [Network ACLs in Provisioning](../../getting-started/dashboard/provisioning/network-acls.md) for examples.
