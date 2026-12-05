---
URL: https://bitwarden.com/help/getting-started-providers/
---

# Provider Portal Quick Start

> [!TIP] Provider Requirements
> Interested in becoming a Provider? To get started, we ask that:
> 
> - Your business has an active Enterprise plan.
> - Your business has a client ready to be onboarded under your Provider.
> 
> [Become a partner](https://bitwarden.com/partners/)

## Why Bitwarden Providers?

Managed service providers (MSPs) often need a way to quickly create and easily administer Bitwarden organizations on behalf of business customers. **Providers** are administration entities that allow those businesses to create and manage [client organizations](https://bitwarden.com/help/getting-started-providers/#client-organization/) through the **Provider Portal**. With the Provider Portal:

- View all clients under MSP management, onboard new and existing clients, access client organizations' collections, and administer services for teams and enterprise organizations.
- Add internal staff as members, assign proper user roles, and delegate administrative duties.
- View time-stamped actions made by users in the Provider Portal, including creation of new client organizations, invitation of new provider users, and when provider users access client organizations.

The Provider Portal is an all-in-one management experience that enables Providers to manage customers’ Bitwarden organizations at scale. The Provider Portal streamlines administration tasks by centralizing a dedicated space to access and support each client, or to create a new one:

![Provider Portal](https://bitwarden.com/assets/7AoSHeZgJJTBXQmpZ13UBr/9971530beac44f2bce4115dde3713f8b/2026-10-09_11-47-39.png)
*Provider Portal*

### Start a Provider

[Contact us](https://bitwarden.com/contact/) to sign up for the Provider program. After you register, a member of the Bitwarden team will contact you and issue an invitation to start a Provider:

![Provider invitation ](https://bitwarden.com/assets/3zxOwQqwIYO3hte6htfbiv/6efe3510d2650923d91245340ddd05b8/2026-10-12_10-11-43.png)
*Provider invitation *

Selecting the **Setup Provider Now** button will prompt you to log in to Bitwarden and fill out some Provider details.

### Onboard users

As the creator of the Provider, you will be automatically given [Provider admin](https://bitwarden.com/help/provider-users/#provider-user-types/) status, allowing you to fully manage all aspects of the Provider and all [client organizations](https://bitwarden.com/help/getting-started-providers/#client-organizations/). Bitwarden strongly recommends that you provision a second Provider admin for failover purposes.

Now, begin adding your employees as [service users](https://bitwarden.com/help/provider-users/#provider-user-types/), which will allow them to administer all client organizations and create new ones or manage the Provider itself:

1. **Invite Users**. From the Provider Portal 🎚️ **Manage** → **Members** tab, invite users as service users (or invite additional Provider admins):

![Add a provider user](https://bitwarden.com/assets/6E5GA111xdiHHkA0gb5LtG/26466120b01e283d6152bdc02a42c93c/2026-10-12_10-25-03.png)
*Add a provider user*
2. **Instruct users to accept invites**. Invited users will receive an email from Bitwarden inviting them to join the provider. Inform users that they should expect an invitation and that they will need to **Log In** with an existing Bitwarden account or **Create Account** to proceed.
3. **Confirm accepted invitations**. To complete the secure onboarding of your provider users, confirm accepted invitations from the Provider Portal **People** tab:

![Confirm invited provider user](https://bitwarden.com/assets/IxUeScxNYYmI4y8jceC5v/c3cbd8dcdcc68c7f3732e8d3ebc9d038/2026-10-12_10-31-05.png)
*Confirm invited provider user*

With an assembled team of service users, you're ready to start setting up [client organizations](https://bitwarden.com/help/getting-started-providers/#client-organizations/).

## Client organizations

Client organizations are any [organization](https://bitwarden.com/help/about-organizations/) that is attached to or administered by a [Provider](https://bitwarden.com/help/providers/#what-are-providers/). To your customers, there's no difference between a "client" organization and a "regular" organization except for who is conducting administration. All Provider members have access to all client organizations, however members of a client organization cannot see or access information about the Provider's other client organizations.

[Provider service users](https://bitwarden.com/help/provider-users/) also have a unique view, the**Admin Console**, where they can manage the items and members, run reporting, and configure organization settings:

![Client organization, Admin Console ](https://bitwarden.com/assets/5fXREt9aHmnVgLLRPBs8yg/9815860c01f09fec9fff071106c2fa4e/2026-10-09_11-58-45.png)
*Client organization, Admin Console *

Members who gain access to a shared vault through a client organization will find shared items in their **All items** view alongside personal items, as well as several methods for filtering the item list to only shared items or items in particular [shared folders](https://bitwarden.com/help/about-shared-folders/):

![Access a shared vault](https://bitwarden.com/assets/4D2tlh9YKPzDY20SYGVKcG/f4278fb2fb94bd4dc358b5bacb00c9ce/2026-10-05_11-42-22.png)
*Access a shared vault*

### Create a client organization

To create a new client organization, you must be a [Provider Admin](https://bitwarden.com/help/provider-users/#provider-user-types/). Navigate to the [bank] **Clients** tab of the Provider Portal and select the + **Add** button → [business] **New Client**:

![Add a client organization](https://bitwarden.com/assets/5WjBETB0YFm7TS1zpIHeSC/c6ccd1c3d79fe48441bddd079097945a/2026-10-12_10-37-07.png)
*Add a client organization*

### Add an existing organization

To add an existing organization, you must be an active provider user **and** the owner of the organization you wish to add. 

> [!NOTE] Add existing org subscription seat limit
> A service user can add members to client organizations, or add client organizations to the provider, as long as the number of users added is within the provider's seat minimum. Only provider admins can increase the seat minimum.

1. Navigate to the [bank] **Clients** tab of the Provider Portal and select the + **New** button → [sitemap] **Existing organization**:

![Add a client organization](https://bitwarden.com/assets/5WjBETB0YFm7TS1zpIHeSC/c6ccd1c3d79fe48441bddd079097945a/2026-10-12_10-37-07.png)
*Add a client organization*
2. The Add existing organization dialogue will appear. Select the organization you wish to add:

![Add existing client organization](https://bitwarden.com/assets/19Ugi6eUIMQgcliZvxwuf3/f144efac68961ad9748108c0b0a7dfe2/2026-10-12_10-42-39.png)
*Add existing client organization*
3. You will be prompted to confirm the subscription and billing changes to your provider subscription. Once complete, select **Add organization**.

### Setup the client organization

With your newly-created client organization, start building the perfect solution for your customer. Exact setup will be different for each client organization based on your customers' needs, but will typically involve:

1. **Create shared folders**. A good first step is to [create a set of shared folders](https://bitwarden.com/help/about-collections/#create-a-collection/), which provide an organizing structure for the vault items you will add to the vault in the next step.

Common shared folder patterns include **by Department** (for example, users in the client's Marketing Team are assigned to a **Marketing** shared folder) or **by Function** (for example, users from the client's Marketing Team are assigned to a **Social Media** shared folder):
2. **Import data**. Once the structure of how you will store vault items is in place, you can begin [importing data to the shared vault](https://bitwarden.com/help/import-to-shared-vault/).

> [!NOTE] Provider restricted access
> Note that you will not be able to directly view, create, or manage individual items.
3. **Configure enterprise policies**. Before beginning the user management portion of setup, [configure enterprise policies](https://bitwarden.com/help/policies/) in order to set rules-of-use for things such as [master password complexity](https://bitwarden.com/help/policies/#master-password-requirements/), [use of two-step login](https://bitwarden.com/help/policies/#require-two-step-login/), and [admin password reset](https://bitwarden.com/help/policies/#account-recovery-administration/).

> [!NOTE] Enterprise policy
> Enterprise policies are **only available to Enterprise organizations**.
4. **Setup login with SSO**. If your customer uses single sign-on (SSO) to authenticate with other applications, [connect Bitwarden with their IdP](https://bitwarden.com/help/about-sso/) to allow authentication with Bitwarden using end-users' SSO credentials.
5. **Create user groups**. For teams and enterprise organizations, [create a set of groups](https://bitwarden.com/help/about-groups/#create-a-group/) for scalable permissions assignment. When you start adding users, add them to groups to have each user automatically inherit the group's configured permissions (for example, access to which shared folders).

One common group-collection pattern is to create **Groups by Department** and **Collections by Function**, for example.

### Invite client users

With the infrastructure for secure and scalable sharing of credentials in place, you can begin inviting users to the organization. Onboarding users to Bitwarden can be accomplished in a few ways, depending on the size of your customer:

1. **For smaller customers**, you can send email invitations to users from the Admin Console **Members** view:

![Invite members as a provider](https://bitwarden.com/assets/4wUO7i6w8y4sqAvwuMVZyd/c8dba6e81db9c21707b3ed6cb69c0c91/2026-10-12_10-56-42.png)
*Invite members as a provider*
2. **For larger customers**who leverage an IdP such as Azure AD, Okta, OneLogin, or JumpCloud, use [SCIM](https://bitwarden.com/help/about-scim/) to provision users.
3. **For larger customers** who leverage a directory service (Active Directory, LDAP, Okta, and more), use [Directory Connector](https://bitwarden.com/help/directory-sync/) to sync organization users from the source directory.

Regardless of whether you invited users from the organization vault, using SCIM, using Directory Connector, or using an [invite link](https://bitwarden.com/help/managing-users/#tab-invite-by-link-1FpWqHUBGbhM3aGLCHtK6P/), the same three-step process (Invite → Accept → Confirm) that you followed when [onboarding provider users](https://bitwarden.com/help/getting-started-providers/#onboard-users/) will apply here as well.

## Managing self-hosted organizations

MSPs can provide admin support for Bitwarden self-hosted instances as well. Provider Portal access to managed customers is currently available for cloud-hosted environments only. To provide administrative services for a self-hosted instance, an additional service seat will need to be purchased to manage the self-hosted instance.

### Enabling the self-hosted instances

1. Create a new Bitwarden user as a service account. This user will be granted access to manage a customer as an owner during the initial installation.

> [!NOTE] New Bitwarden user service account
> If your client organizations are hosted on the same server, this service account could be a single user that is granted access to all organizations. Otherwise, create a separate service account for each customer or server.
2. Save the newly created user's credentials in your internal Bitwarden vault.

> [!NOTE] New credential account
> The purpose of this step is to save the credentials, you are not required to invite the user to your organization.
3. Access the **Provider Portal** from the main navigation bar. [Create a new client organization](https://bitwarden.com/help/getting-started-providers/#create-a-client-organization/) from the Provider Portal.
4. During the creation of the client organization, add the service user account that was created in **step 1.**
5. Access the client via the Provider Portal to download the organization license.
6. Deploy the Bitwarden self-hosted instance and [apply the organization license](https://bitwarden.com/help/licensing-on-premise/#apply-organization-license/).
7. Promote a user as the new owner at your managed customer.

> [!NOTE] provider portal custom user
> Optionally, once the new user has been promoted to manager of the customer organization, your service account user can be downgraded to a custom admin role.
