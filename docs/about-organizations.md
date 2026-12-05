---
URL: https://bitwarden.com/help/about-organizations/
---

# Organizations and Shared Vaults

Organizations and shared vaults facilitate [secure sharing](https://bitwarden.com/help/sharing/) of logins, notes, cards, and identities through a shared vault that members can access. Members of a shared vault will find shared items in their **All items** view alongside personal items, as well as several methods for filtering the item list to only shared items or items in particular [shared folders](https://bitwarden.com/help/about-shared-folders/):

![Access a shared vault](https://bitwarden.com/assets/4D2tlh9YKPzDY20SYGVKcG/f4278fb2fb94bd4dc358b5bacb00c9ce/2026-10-05_11-42-22.png)
*Access a shared vault*

[Administrators](https://bitwarden.com/help/user-types-access-control/) can also access the**Admin Console**, where they can manage items and members, run reporting, and configure organization settings:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*

### Types of shared vaults

Bitwarden offers a variety of plans to meet your business's or family's needs. The key differences are:

| **Type** | **Description** |
|------|------|
| Free shared vault | **Free** allows two users to securely share in up to two [shared folders](https://bitwarden.com/help/about-shared-folders/). |
| Families vault | **Families** allows six users to securely share in unlimited [shared folders](https://bitwarden.com/help/about-shared-folders/). |
| Teams organization vault | **Teams** allows unlimited users (billed per user) to securely share in unlimited [shared folders](https://bitwarden.com/help/about-shared-folders/) and offer a suite of operational tools such as [event logs](https://bitwarden.com/help/event-logs/). |
| Enterprise organization vault | **Enterprise** allows unlimited users (billed per user) to securely share in unlimited [shared folders](https://bitwarden.com/help/about-shared-folders/) and adds enterprise-only features such as [login with SSO](https://bitwarden.com/help/about-sso/) and [policies](https://bitwarden.com/help/policies/) to your suite of operational tools. |

### Comparing shared vaults with premium

Organizations and shared vaults enable **secure sharing of vault items between multiple users**.

[Premium individual plans](https://bitwarden.com/pricing/) unlock premium password security and management features, including advanced 2FA options, the Bitwarden authenticator (TOTP), encrypted file attachments, and more, but premium individual **does not include secure data sharing.**

> [!TIP] Paid orgs include premium features
> Families, Teams, and Enterprise plans **automatically** include those premium features (advanced 2FA options, Bitwarden authenticator (TOTP), and more) for **every** enrolled user.

### Comparing shared vaults with providers

[Providers](https://bitwarden.com/help/providers/) are vault-administration entities that allow businesses such as managed service providers (MSPs) to quickly create and administer **multiple Bitwarden organizations and shared vaults** on behalf of business customers.

## Add a shared vault

> [!NOTE] Upgrading an organization
> Already have a shared vault that you'd like to upgrade for [additional features](https://bitwarden.com/pricing/)?
> 
> 1. In the Admin Console, navigate to your organization's **Billing** → **Subscription**view.
> 2. Select the **Upgrade plan** button.

Shared vaults are created and administered from the [web app](https://bitwarden.com/help/getting-started-webvault/). If you are new to Bitwarden, [create an account](https://bitwarden.com/go/start-free/) before you start, then proceed with these instructions:

1. Navigate to the **Settings**→ **Add plan** button in the Bitwarden web app:

![Add a plan](https://bitwarden.com/assets/3eSqWiTIuPSFxXdo5AAjT9/a56345c66867dc93f60cf4c7bb655534/2026-10-05_11-57-32.png)
*Add a plan*

Enter a **Vault name** and a **Billing email** we can reach you at. Learn [what the holder of your billing email is allowed to do](https://bitwarden.com/help/update-billing-info/#update-billing-email/).
2. **Choose your plan**. Bitwarden offers plans suited to any need. Check out the [feature-by-feature breakdown](https://bitwarden.com/pricing/) to figure out which is best for you.

> [!TIP] Paid orgs include premium features
> Families, Teams, and Enterprise plans **automatically** include those premium features (advanced 2FA options, Bitwarden authenticator (TOTP), and more) for **every** enrolled user.
3. If you chose **Free**, you're all set! If you chose one of the paid plans:

 - **Families/Teams/Enterprise:** Your plan comes with 5 GB of encrypted [storage for attachments](https://bitwarden.com/help/attachments/). Add **Additional storage (GB)** for $0.33 per GB per month.
 - **Teams/Enterprise:** Specify the number of **user seats** you need. Seats will be added if you exceed this number, unless you [specify a limit](https://bitwarden.com/help/manage-subscription-seats-in-your-organization/#set-a-seat-limit/).
 - **Teams/Enterprise:** Choose whether you would like to be billed annually or monthly. Families can only be billed annually.
4. Once you are happy, enter your **Payment information** (not required for Free) and select **Submit**.

> [!TIP] Free trial length
> New Families, Teams, and Enterprise plans have a 14 day free trial built in. We won't charge you until your trial is over, and you can cancel your subscription at any time from the Admin Console **Settings** view.

Once you have started your plan, create a [shared folder](https://bitwarden.com/help/about-shared-folders/), [invite users](https://bitwarden.com/help/managing-users/), and [start sharing](https://bitwarden.com/help/sharing/).

## Shared folders and groups

Shared folders and groups are organizational tools that allow you to share data securely and manage access at scale:

#### Shared folders

Shared folders are your tool for relating together **multiple vault items** for secure and scalable sharing. You might, for example, add Hubspot, Salesforce, and other similar credentials into a **Sales Tools** shared folder so they can be safely accessed by only that team and easily shared with new members you bring onboard.

Each shared folder has specific [permissions](https://bitwarden.com/help/user-types-access-control/#permissions/) set for it that determine who can do what with the shared folder and its contents. These permissions are distinct from [member role](https://bitwarden.com/help/user-types-access-control/#default-roles/), and the two work in tandem to protect your data.

Shared folders also have several [settings that can be globally applied](https://bitwarden.com/help/shared-folder-settings/) to further customize access to shared credentials.

#### Groups

Groups are your tool for relating **multiple members** for secure and scaleable sharing. Your might, for example, add your Account Executives and SDRs into a **Sales Team** group and provision that group access to your **Sales Tools**shared folder. Once you configure that group's [permissions](https://bitwarden.com/help/shared-folder-permissions/) for that shared folder, anyone who joins the group will automatically inherit those permissions.
