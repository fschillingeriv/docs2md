---
URL: https://bitwarden.com/help/claimed-domains/
---

# Claimed Domains

Enterprise organizations can claim ownership of a domain (e.g. `mycompany.com`) using a unique DNS TXT record. Claiming a domain lets you block outside sign-ups on matching email addresses, delete claimed member's accounts instead of removing them, and give those members a faster SSO login experience. Learn more about how you can benefit [once your domain is claimed](https://bitwarden.com/help/claimed-domains/#once-your-domain-is-claimed/).

> [!NOTE] Claimed domains do not automatically invite
> Claiming a domain doesn't automatically invite anyone or add seats to your subscription. It only takes effect for users who are already confirmed members. A claimed domain will automatically populate the first time in **Allowed domains** when generating an [invite link](https://bitwarden.com/help/managing-users/#invite-by-link/). This will not persist if the domain is removed from the list, deactivated or rotated.

## Claim a domain

Before claiming a domain, ensure that:

- No other Bitwarden organization has verified the domain.
- Your company has ownership of the domain.

Bitwarden uses a DNS TXT record to validate a domain claim. This DNS TXT record must be kept active and available at all times, as Bitwarden continually checks for it. To claim a domain, complete the following steps as an [admin or owner](https://bitwarden.com/help/user-types-access-control/#member-roles/): 

1. Log in to the Bitwarden [web app](https://bitwarden.com/help/getting-started-webvault/) and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Navigate to **Settings** → **Claimed domains**.
3. On the **Claimed domains**screen you will see a list of active domains, along with status checks and options. If you have no active domains, select **Add domain**.

> [!TIP] Claimed a domain for the first time
> When you claim a domain, the [single organization policy](https://bitwarden.com/help/policies/#single-organization/) is automatically activated during the claiming workflow. Domains that were claimed prior to the 2025.3.0 release do not automatically activate this policy, however, any subsequent domains claimed by the organization do.
4. In the pop-up window, enter a **Domain name** and select **Next**.

> [!NOTE] domain format
> The format of the domain name entry **should not** include `https://` or `www.`.
5. On the **Claim domain** popup, copy the **DNS TXT record** and add it in your DNS provider:

![Claiming a domain](https://bitwarden.com/assets/6WJAs5AXufz8zSiVjEp5aA/b376cbf8fdd1c3a6c1150728db022a07/2026-10-06_10-11-50.png)
*Claiming a domain*
6. Select **Claim domain**.

### Manage your domains

You can manage and view the status of your domains from the **Claimed domains** page. When successful, your domains will have a status of **Claimed**:

![Claimed domain](https://bitwarden.com/assets/1sgIhVJzsRce0VyNIvH1ze/511d47a143799b45a9c231e24cb9bd64/2026-10-06_10-15-54.png)
*Claimed domain*

Use the ⋮ menu located on the right side of the domain to:

- Edit or delete a domain.
- **Copy DNS TXT record**to provide it to your DNS provider.
- Manually **verify domain** if automatic claiming was not successful.

> [!TIP] If you need to edit your domain
> Before updating your claimed domain in Bitwarden, verify that your TXT record is publicly visible using the `dig` command:
> 
> 
> ```bash
> dig your.domain.com TXT
> ```
> 
> **If the wrong TXT record is found**, your DNS changes may need more time to propagate. **If the right TXT record is found but claiming still fails**, your Bitwarden server may be configured to use an internal DNS server than the public one in which the update was made.

Domain claiming activities are logged in the organization event logs. To view events, navigate to **Reporting** → **Event logs** in the Admin Console.

> [!NOTE] Domain verification attempts 
> Bitwarden attempts to verify the domain 3 times during the first 72 hours. If the domain has not been verified within 7 days after the 3rd attempt, the domain is removed from your organization.

## Once your domain is claimed

Once your domain is claimed and verified, you'll gain access to the following:

### Block account creation for claimed domains

Turn on [this policy](https://bitwarden.com/help/policies/#block-account-creation-for-claimed-domains/) to prevent email accounts with matching domains (e.g. `jdoe@mycompany.com`) from creating Bitwarden accounts outside your organization. When the policy is on, email accounts with matching domains can only be used to create Bitwarden accounts by being invited to join.

> [!TIP] Block account creation on cloud when self-hosting
> If you're self-hosting Bitwarden but want to **block account creation on both your self-hosted server and a Bitwarden cloud server**, you must claim your domain and activate the **Block account creation** policy option on both servers.

### Claimed member accounts

Onboarded member accounts that use an email address with a matching domain (e.g. `jdoe@mycompany.com`) will automatically be [claimed by your organization](https://bitwarden.com/help/claimed-accounts/), resulting in a few key changes to the way the account works:

> [!NOTE] Clarifying claimed member prereqs
> A user must have a matching domain **and** be a [confirmed member](https://bitwarden.com/help/managing-users/#confirm/) to be considered a claimed account. Claiming a domain **does not** automatically invite any users and therefore will not in and of itself add to your subscription seat count.

| Claimed account benefit | Description |
|------|------|
| Managed account email and name updates | Administrators can [change the email address and name](https://bitwarden.com/help/change-members-account-email-and-name/) on claimed member accounts that do not have a master password, such as those set up with trusted devices or Key Connector. |
| Managed account deletion | Claimed member accounts can be outright deleted by administrators, instead of only being able to be [removed](https://bitwarden.com/help/delete-member-accounts/#remove-an-account/). Owners and admins can delete a claimed account from the Admin Console's **Members** page using the ellipses menu. |
| Restrict access to account actions | Users with member accounts are restricted from changing the domain of their email address, leaving the organization, purging their vault, and deleting their account. |
| Easier SSO workflow | During SSO authentication, these members automatically bypass the step that would require them to enter an [SSO identifier](https://bitwarden.com/help/using-sso/#get-your-organization-identifier/). |
| Automatically verified emails | These members have their [email automatically verified](https://bitwarden.com/help/product-faqs/#q-what-features-are-unlocked-when-i-verify-my-email/) when on-boarded. |

Members that do not have claimed accounts can be [removed](https://bitwarden.com/help/remove-users/#remove-members-from-an-organization/) instead of outright deleted.

> [!NOTE] Claimed accounts with Directory Connector and SCIM
> Directory Connector and SCIM do not have the ability to delete claimed accounts. Deleting an account can only be done by admins and owners from the web app Admin Console.
