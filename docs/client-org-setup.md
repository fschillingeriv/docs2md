---
URL: https://bitwarden.com/help/client-org-setup/
---

# Start a Client Organization

This article will walk you through the [creation of a client](https://bitwarden.com/help/client-org-setup/#create-a-client-organization/) and outline a typical [setup procedure](https://bitwarden.com/help/client-org-setup/#initial-setup-procedure/) for getting started administering a client's setup.

## Create a client organization

To create a client you must be a [Provider admin](https://bitwarden.com/help/provider-users/#provider-user-types/):

1. Open the Provider Portal using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Navigate to the [bank] **Clients** tab of the Provider Portal and select + **Add** → [business]**New client**:

![Add a client organization](https://bitwarden.com/assets/5WjBETB0YFm7TS1zpIHeSC/c6ccd1c3d79fe48441bddd079097945a/2026-10-12_10-37-07.png)
*Add a client organization*
3. On the New client organization screen

 - Select whether to create a **Teams** or **Enterprise**client.
 - Enter an **Organization name**, **Client owner email**, and **Seats**.

The amount of available unassigned seats, that is seats that you have paid for but aren't utilizing, will be shown on this screen. Should you go above this number, a number of additional seats purchased will be shown. [Learn more](https://bitwarden.com/help/provider-billing/).

> [!NOTE] Owner invitation
> An invitation will automatically be sent to the **Client owner email** to join the organization as an [owner](https://bitwarden.com/help/user-types-access-control/).
4. Once you are happy with the client, select **Add organization**.

Once created, navigating to the client from the Provider Portal will bring you to the client's Admin Console, from which you can fully complete [initial setup](https://bitwarden.com/help/client-org-setup/#initial-setup-procedure/) and engage in [ongoing administration](https://bitwarden.com/help/manage-client-orgs/):

![Client organization, Admin Console ](https://bitwarden.com/assets/5fXREt9aHmnVgLLRPBs8yg/9815860c01f09fec9fff071106c2fa4e/2026-10-09_11-58-45.png)
*Client organization, Admin Console *

## Initial setup procedure

With your newly-created client, you are ready to start building the perfect solution for your customer. Exact setup will be different for each client depending on your customers' needs, but typically will involve the following steps:

1. **Create shared folders**. A good first step is to [create a set of shared folders](https://bitwarden.com/help/about-collections/#create-a-collection/), which provide an organizing structure for the vault items you will add to the vault in the next step.

Common shared folder patterns include **by Department** (for example, users in the client's Marketing Team are assigned to a **Marketing** shared folder) or **by Function** (for example, users from the client's Marketing Team are assigned to a **Social Media** shared folder):
2. **Import data**. Once the structure of how you will store vault items is in place, you can begin [importing data to the shared vault](https://bitwarden.com/help/import-to-shared-vault/).

> [!NOTE] Provider restricted access
> Note that you will not be able to directly view, create, or manage individual items.
3. **Configure enterprise policies**. Before beginning the user management portion of setup, [configure enterprise policies](https://bitwarden.com/help/policies/) in order to set rules-of-use for things such as [master password complexity](https://bitwarden.com/help/policies/#master-password-requirements/), [use of two-step login](https://bitwarden.com/help/policies/#require-two-step-login/), and [admin password reset](https://bitwarden.com/help/policies/#account-recovery-administration/).

> [!NOTE] Enterprise policy
> Enterprise policies are **only available to Enterprise organizations**.
4. **Setup login with SSO**. If your customer uses single sign-on (SSO) to authenticate with other applications, [connect Bitwarden with their IdP](https://bitwarden.com/help/about-sso/) to allow authentication with Bitwarden using end-users' SSO credentials.
5. **Create user groups**. For teams and enterprise plans, [create a set of groups](https://bitwarden.com/help/about-groups/#create-a-group/) for scalable permissions assignment. When you start adding users, add them to groups to have each user automatically inherit the group's configured permissions (for example, access to which shared folders).

One common group-collection pattern is to create **Groups by Department** and **Collections by Function**, for example.
6. **Start inviting users**. Now that the infrastructure for the secure and scalable sharing of credentials is in place for your client, you can begin [inviting users to the client](https://bitwarden.com/help/managing-users/#add-new-members/). To ensure the security of the client, Bitwarden applies a three-step process for onboarding new users, **Invite** → **Accept**→ **Confirm**.

> [!TIP] SCIM & BWDC for Providers.
> **If your customer uses directory service** or IdP (such as Active Directory, an LDAP, or Okta), use [SCIM](https://bitwarden.com/help/about-scim/) or [Directory Connector](https://bitwarden.com/help/directory-sync/) to automatically sync organization users from the source directory. Optional, turn on the **Automatically send email invitations** setting in [SCIM](https://bitwarden.com/help/about-scim/#invite-users-after-provisioning/) or [Directory Connector](https://bitwarden.com/help/user-group-filters/#automatically-send-email-invitations/) for quick user provisioning.
