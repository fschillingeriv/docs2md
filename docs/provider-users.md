---
URL: https://bitwarden.com/help/provider-users/
---

# Provider Users

## Onboard provider users

To ensure the secure administration of your clients, Bitwarden applies a three-step process for onboarding a new Provider member, [Invite](https://bitwarden.com/help/provider-users/#invite/) → [Accept](https://bitwarden.com/help/provider-users/#accept/) → [Confirm](https://bitwarden.com/help/provider-users/#confirm/).

### Invite

To invite users to your Provider:

1. Log in to Bitwarden and and open the Provider Portal using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Open the **Manage** → **Members** view and select the + **Invite member** button:

![Add a provider user](https://bitwarden.com/assets/6E5GA111xdiHHkA0gb5LtG/26466120b01e283d6152bdc02a42c93c/2026-10-12_10-25-03.png)
*Add a provider user*
3. On the Invite member panel:

 - Enter the **Email** address where new users should receive their invites. You can add up to 20 members at a time by comma-separating email addresses.
 - Select the **User type** to be applied to this batch of users. [User type](https://bitwarden.com/help/provider-users/#provider-user-types/) will determine what access these users will have to the provider. **Both user types** will be able to fully administer any [client](https://bitwarden.com/help/client-org-setup/).
4. Click **Save** to invite the designated users to join the Provider.

> [!NOTE] Resend Provider Invitations
> **Invitations expire after five days**, at which point the user will need to be re-invited. Re-invite users in bulk by selecting each user and using the ⋮ option menu to **Resend invitations**:
> 
> 
> ![Resend provider invitation ](https://bitwarden.com/assets/6Sx6YxDzCYoaw7qFGgMvvv/cab049c3e849b741086f95f8dab39fea/2026-10-12_11-48-08.png)
> *Resend provider invitation *

### Accept

Invited users will receive an email from Bitwarden inviting them to join the Provider. Clicking the link in the email will open a Bitwarden invitations window. **Log In** with an existing Bitwarden account or **Create Account** to accept the invitation.

### Confirm

To confirm accepted invitations to your Provider:

1. In the Provider Portal, navigate to the **Manage**→**Members** view.
2. Select any `Accepted` users and use the ⋮ options menu to ✓ **Confirm selected**:

![Confirm invited provider user](https://bitwarden.com/assets/IxUeScxNYYmI4y8jceC5v/c3cbd8dcdcc68c7f3732e8d3ebc9d038/2026-10-12_10-31-05.png)
*Confirm invited provider user*
3. On the panel that appears, verify that the [fingerprint phrases](https://bitwarden.com/help/fingerprint-phrase/) for new users match those they can find in their **Settings** → **My account**screen. Each fingerprint phrase is unique to its account, and ensures a final layer of oversight in securely adding users. If they match, select **Confirm**.

## Deprovision users

To remove users from your Provider:

1. In the Provider Portal, navigate to the **Manage**→**Members** view.
2. Select the members you want to remove from the provider and use the ⋮ options menu to [close] **Remove**:

![Remove provider user](https://bitwarden.com/assets/DC18TP9xNK1V8768meTDT/a573fe370b9d5360ecf8645bb464cfa1/2026-10-12_11-53-20.png)
*Remove provider user*

## Provider user types

> [!NOTE] Managing distinct user types
> **Managing a client's users?** Organizations have a set of [member roles and access controls](https://bitwarden.com/help/user-types-access-control/) that are distinct from Provider user types.

Bitwarden Provider users can be granted one of two user types to manage their access to the Provider. **Both user types will be able to fully administer any client.** Bitwarden strongly recommends that you provision a second user with a Provider admin role for failover purposes.

You can set user types when you [invite](https://bitwarden.com/help/provider-users/#invite/) provider users, or at any time from the **Manage** → **Members** screen in your Provider Portal. User types include:

| **Role** | **Description** |
|------|------|
| Service user | Service users can access and manage all [client](https://bitwarden.com/help/client-orgs/), including: - Create or delete Shared folders - Assign users and user groups to Shared folders - Assign users to user groups - Create or delete user groups - Invite and confirm new users - Manage enterprise policies - View event logs - Manage password reset - [Import](https://bitwarden.com/help/import-to-shared-vault/) data into a shared vault - Configure organization settings, including [SSO](https://bitwarden.com/help/about-sso/), [Duo Two-Step Login](https://bitwarden.com/help/setup-two-step-login-duo/), and [Claimed domains](https://bitwarden.com/help/claimed-domains/). - Access the client organization's API key for use with the Bitwarden Public API. - Add or remove seats from a client, as long as they're within the [total seats available to the provider](https://bitwarden.com/help/provider-billing/#about-provider-billing/) |
| Provider admin | Provider admins manage all aspects of the provider and all client organizations. Provider admins can do all of the above, plus: - Create new clients - Invite and confirm new service users and provider admins - View provider event logs - Edit provider settings - Manage billing, subscription, and [total seats available to the provider](https://bitwarden.com/help/provider-billing/#about-provider-billing/) |

> [!NOTE] Providers cannot export or access hidden ciphers
> Service users and provider admins cannot [export](https://bitwarden.com/help/export-shared-vaults/) a client organization's shared vault or view items in the shared vault.
