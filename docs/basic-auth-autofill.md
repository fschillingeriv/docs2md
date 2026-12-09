---
URL: https://bitwarden.com/help/basic-auth-autofill/
---

# Autofill Basic Auth Prompts

Some sites ask for a username and password in a prompt drawn by the browser itself, rather than in a form on the page. These are called basic authentication (or native authentication) prompts:

![Basic Auth Prompt ](https://bitwarden.com/assets/6rUtQ8FzPTPuKM0sXZ4iyc/3fc116ce5eba8bc70f8dbebfac0eafa6/basic-auth-prompt.png)

Bitwarden browser extensions for **Chrome, Edge, Firefox, and Opera** can answer these prompts for you. Basic auth autofill is **turned off by default**.

## Turn on basic auth autofill

Basic auth autofill is turned on **separately for each individual login item** from browser extensions. When turned on for a login item, that status is saved and synced between apps. To turn it on:

1. Open the login item and select **Edit**.
2. In the **Autofill options** section, check that the login has a URI for the site that shows the basic auth prompt. Learn [how match detection affects where a login is offered](https://bitwarden.com/help/basic-auth-autofill/#how-match-detection-affects-where-a-login-is-offered/).
3. In the **Additional options** section, check the **Fill browser login pop-up prompts** checkbox:

![Fill browser login pop-up prompts](https://bitwarden.com/assets/5uLh7IOxZO7BqrpaNWWRSc/78b5a36af990bd364482cb3521809834/2026-12-01_12-50-15.png)
*Fill browser login pop-up prompts*
4. Select **Save**.

> [!NOTE] Basic auth autofill for organization items
> For organization items, anyone who can edit the item can turn on basic auth autofill, and the setting applies to everyone the item is shared with. When a member uses an organization item to answer a basic auth prompt, an event is recorded in the organization's [event logs](https://bitwarden.com/help/event-logs/).

### Client and item type support

- Editing and saving the login from a Bitwarden app on a version prior to support for basic auth autofill can turn the setting off, so keep your Bitwarden apps up to date.
- The Safari browser extension is not supported.
- Basic auth autofill cannot be turned on for other item types.

## Use basic auth autofill

When a site asks for basic authentication, the browser extension checks your unlocked vault for logins that [match the site](https://bitwarden.com/help/basic-auth-autofill/#how-match-detection-affects-where-a-login-is-offered/) and have the **Fill browser login pop-up prompts** option turned on:

- **If there are no matching logins with the setting turned on,** or if your vault is locked, Bitwarden does nothing and your browser shows its usual prompt.
- **If there is at least one,** the extension opens a Bitwarden pop-out in place of the browser's natively drawn prompt.

![Autofill a basic auth prompt](https://bitwarden.com/assets/4rhv4FzecdjbDSYMdDm8ol/2287f03e974b0dce1e941297f1005d59/2026-12-01_12-53-38.png)
*Autofill a basic auth prompt*

> [!TIP] Use the browser's own basic auth prompt
> To type your credentials into the browser's own prompt instead, select **Use browser instead**. No credentials are sent if you close the window, lock your vault, or switch accounts.

On that pop-out:

1. Read the address at the top of the pop-out, shown as **Log in to {site}**, and [check that it looks correct before you choose a login](https://bitwarden.com/help/basic-auth-autofill/#checking-the-site-before-logging-in/).
2. Select the login you want to use. Every login that both matches the URI and has the **Fill browser login pop-up prompts** option turned on will be offered, including shared items.
3. If the login has [master password re-prompt](https://bitwarden.com/help/master-password-re-prompt/) turned on, enter your master password when asked.

Once you select the login to use, Bitwarden sends the username and password to the site and closes the pop-out. Bitwarden **never** sends credentials to a basic auth prompt without you actively choosing a login to autofill when configured in this way.

> [!NOTE] Browsers remember basic auth credentials
> After you log in to a site with basic auth, your browser usually remembers those credentials and sends them by itself until you close the browser. The site doesn't ask again, so Bitwarden doesn't open its window. To log in with a different login, close and reopen your browser or use a private window.

## More information

### Checking the site before logging in

The pop-out window shows the address that will receive your credentials: its scheme, host, and port, such as `https://router.example.com:8443`. It doesn't show the page path. Before you choose a login, check that:

- The host is the one you expect, including any subdomain. For example, `https://example.com.attacker.net` is not `https://example.com`.
- The address starts with `https://`. If it starts with `http://`, your username and password will be sent without encryption. Basic auth prompts send credentials with every request, so only use them over `http://` on a network you trust, such as a device on your home network.

If anything about the address looks wrong, select **Use browser instead** or close the pop-out.

### How match detection affects where a login is offered

Each URI on a login has a [match detection](https://bitwarden.com/help/uri-match-detection/) option that decides which sites the URI matches. Bitwarden uses the same option to decide which basic auth prompts a login is offered for:

| Match detection | Where the login is offered for basic auth |
|------|------|
| **Base domain** | Any host on the same base domain, including other subdomains and [equivalent domains](https://bitwarden.com/help/uri-match-detection/#equivalent-domains/). This is the widest option. |
| **Host** | Only the exact host and port in the URI. |
| **Starts with** | Only addresses that begin with the full URI. |
| **Exact** | Only the exact address in the URI. |
| **Regular expression** | Any address the expression matches. Expressions aren't anchored and aren't case-sensitive, so `https://example.com` also matches `https://example.com.attacker.net/`. |
| **Never** | Not offered for that URI. |

**Base domain** and **Host** don't consider whether the address starts with `http://` or `https://`, so a login saved with an `https://` URI can be offered to the same host over `http://`. Check the address in the Bitwarden pop-out before you choose a login.

For basic auth, **Host** or **Exact** is usually the safest choice, because the login is offered to as few addresses as possible.

### Use different match detection for basic auth and form autofill

A URI's match detection applies both to basic auth prompts and to autofilling forms on pages. If you want a login to autofill forms broadly, for example with **Base domain**, but only be offered for basic auth on one host, use two copies of the login:

1. Open the login item and [clone it](https://bitwarden.com/help/managing-items/).
2. On the copy, set its URIs to **Host** or **Exact**, turn on basic auth autofill, and save.
3. On the original, leave basic auth autofill turned off.

The copy is offered for basic auth prompts, and the original continues to autofill forms on pages. If you need to change the password, update both items.
