# Edge Auth
Edge Auth puts a login in front of any part of your sites, and it is enforced at the edge of our network, before the request reaches your origin. People who are allowed in sign in with the account you choose (Google, Microsoft, GitHub...); everyone else sees a sign-in screen and goes no further.

You don't need a VPN and you don't have to change your application. It's a good fit for staging environments, admin panels, internal tools or any area that should only be open to your team.

**You'll find it under Configuration → Edge Auth.**

![](../.gitbook/assets/edge-auth.png)

### How it works

Edge Auth is built around ACLs. Each ACL is one protected area, and it defines:

* The hosts where the login applies.
* How people sign in: with which identity providers.
* Who may get in: the email addresses or domains that are allowed.

Your VCL configuration decides which paths of the site each ACL guards, so you can protect /admin/, a whole staging site or any other area.

To protect an area, you follow three steps:

1. Create the ACL in the dashboard.
2. Add the VCL snippet that applies it to the paths you want.
3. Follow the sign-ins in the dashboard.

{% hint style="warning" %} Creating an ACL doesn't protect anything on its own. The protection starts when you add the snippet to your VCL and deploy it. {% endhint %}

### The Edge Auth page

The page lists all the ACLs of your account. Use the Search by name box to find one quickly. The table shows:

| Column | What it shows |
| --- | --- |
| Name | The name of the ACL and, below it, the name your VCL uses for it, such as c123_staging. |
| Hosts | The hostnames where the login applies. |
| Sign in with | The identity providers people can use. |
| Sign-Ins (7d) | How many sign-ins there have been in the last seven days. |
| Active | Whether the ACL is currently active. |
| Updated | When the ACL was last changed. |
| Actions | Activity and events, Edit and Delete |

At the bottom you can choose how many rows per page to show, and you'll see the number of records and the time of the last update.

### Creating an ACL
1. Click New ACL.
2. Fill in the form:

| Field | What to enter |
| --- | --- |
| **Name** | A name for the protected area, with lowercase letters, digits, `_` and `-` (for example, staging). Your VCL names it as `c<company ID>_<name>`, for example `c123_staging.` |
| **Active** | Switch it on to enforce the login. If you switch it off, nobody gets in until you switch it back on. |
| **Hosts** | The hostnames where the login is valid. Pick your sites from the list or type any other host. |
| **Identity** **providers** | How people can sign in: Google, Microsoft, GitHub, Transparent Edge or Email code. You can choose several. |
| **Token** **lifetime (seconds)** | How long the site cookie lasts before access is checked again. If you leave it empty, it's 15 minutes. |
| **Session lifetime (seconds)** | How long a sign-in is remembered before asking the user to sign in again. If you leave it empty, it's 12 hours. |



3. In Entries, add who may sign in (see below).
4. Click Create ACL. Discard closes the form without saving anything.

{% hint style="info" %} Changes reach the edge in about a minute, also for the people who are already signed in. {% endhint %}

**Who may sign in**

In Entries you list the people who are allowed in. You can add:

* An email address, such as `ana@example.com.`
* A whole domain, writing it with an at sign, such as `@example.com:` everyone with an address at that domain can get in.

Paste one or many, separated by line breaks, commas or spaces, and click **Add to list** (or press Enter). The list shows how many entries there are, for example Entries (2).

{% hint style="warning" %} With no entries, the area is closed to everyone. Add your own email address or domain before you turn the ACL on, or you won't be able to get in either. {% endhint %}

#### Turning it on in your VCL

When you open an ACL, the Turn it on in your VCL card gives you the snippet you need. Click Copy, paste it into your VCL configuration and deploy it. Change `^/admin/` to the path you want to protect:


```
if (req.url ~ "^/admin/") {
    set req.http.TCDN-Auth-ACL = "c123_staging";
    call protect_with_login;
}
```


The snippet already includes the name of your ACL. From then on, requests for that path go through the login.

#### Following the activity
#### 
Click Activity and events (in the list) or open an ACL to see what's happening with its sign-ins. The page has two tabs.

**Activity**

A summary of the sign-ins of the last 24 hours, seven days or 30 days. Choose the period at the top right. The figures refresh at most every 30 seconds.


| Card | What it counts |
| --- | --- |
| **Approved** | Sign-ins that were allowed in. |
| **Denied** | Sign-ins that were refused. |
| **Failed** | Sign-ins that couldn't be completed. |
| **Unique users** | Different people who signed in. |


Below, **Sign-ins** over time shows how they evolve and By identity provider shows which accounts people use. Until someone visits the protected area, both say No sign-ins yet: activity shows up once your VCL protects an area and someone visits it.

**Events**

The detail of every step of every sign-in, newest first. The table shows **Time, Outcome, Who, Where, Event and IP.** Use the filters at the top right to narrow it down:

* **All:** the main events, without the intermediate steps.
* **Approved, Denied and Failed:** only that outcome.
* **Info:** the intermediate steps.

Use Newer and Older to move through the list, and choose how many rows per page you want.

#### Changing an ACL

Click Edit, in the list or inside the ACL, to change its hosts, identity providers, lifetimes and entries. In the Entries list you can search with Filter and remove everyone at once with Remove all.

{% hint style="info" %} To stop the login for a while without losing the settings, switch Active off. Remember that, while it's off, nobody gets in. {% endhint %}

#### Deleting an ACL

Click Delete to remove an ACL. Remember to also remove the snippet from your VCL.
