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
