---
URL: https://bitwarden.com/help/microsoft-entra-id-scim-integration/
---

# Microsoft Entra ID SCIM

System for cross-domain identity management (SCIM) can be used to automatically provision and de-provision members and groups in your Bitwarden organization. 

> [!NOTE] SCIM vs. BWDC
> SCIM integrations are available for **Teams and Enterprise**. Customers not using a SCIM-compatible identity provider may consider using [Directory Connector](https://bitwarden.com/help/directory-sync/) as an alternative means of provisioning.

This article will help you configure a SCIM integration with Azure. Configuration involves working simultaneously with the Bitwarden Admin Console and Azure Portal. As you proceed, we recommend having both readily available and completing steps in the order they are documented.

> [!TIP] Entra ID Soft Guide
> **Already an expert?** Skip the instructions in this article and download the quick configuration guide to setup SSO and SCIM with Entra ID.
> 
> ⬇️ [Quick reference guide](https://bitwarden.com/assets/1Qe8NasMRjmKyO575a9i5w/7b8fb2eb28b1939149868eca0ca38797/entra-id-guide.pdf)

## Enable SCIM

> [!NOTE] Self-hosting SCIM
> **Are you self-hosting Bitwarden?** If so, complete these steps to [set up SCIM for your server](https://bitwarden.com/help/self-hosting-scim/) before proceeding.

To start your SCIM integration, open the Admin Console and navigate to **Settings**→ **SCIM provisioning**: 

![SCIM in the Admin Console](https://bitwarden.com/assets/6sw1kuK7GuZ3dfQkkbs6rV/590ea807938599b21a5c4dd6e34e6200/2026-10-06_09-04-47.png)
*SCIM in the Admin Console*

Select the **Enable SCIM**checkbox and take note of your **SCIM URL**and **SCIM API Key**. You will need to use both values in a later step.

By default, a user provisioned through SCIM is placed into a [Staged status](https://bitwarden.com/help/managing-users/#member-statuses/) from which they can be [issued an invitation to join the organization](https://bitwarden.com/help/managing-users/#invite-staged-members/). You can change this behavior with the **Automatically send email invitations** setting, found on the same **Settings** → **SCIM provisioning** screen referenced above:

- When **On**, users are issued email invitations automatically as soon as they're provisioned.
- When **Off**, users are placed into a [Staged status](https://bitwarden.com/help/managing-users/#member-statuses/) instead of being invited immediately. Staged users: 

 - Do not receive an invitation email.
 - Do not occupy a license seat.
 - Are not subject to your organization's policies.

> [!TIP] For Entra, don't have SCIM send emails
> For Entra, it is **highly recommended** that you keep this setting **Off** and issue invitations using the Admin Console.

## Create an enterprise application

> [!TIP] SCIM if SSO already exists (Azure).
> If you are already using this IdP for SAML SSO, open that existing enterprise application and [skip to this step](https://bitwarden.com/help/microsoft-entra-id-scim-integration/#enable-provisioning/). Otherwise, proceed with this section to create a new application

In the Azure Portal, navigate to **Microsoft Entra ID**and select **Enterprise applications**from the navigation menu:

![Enterprise applications ](https://bitwarden.com/assets/69h0vJlyvkF5J6tsKfQ7jd/4994ed3200bdce4b5faea87e1ac2de83/Enterprise_application.png)

Select the + **New application** button:

![Create new application ](https://bitwarden.com/assets/7f6vbFmJRpfwDXbjHNKp1i/c314ef0bcbb68306858fa0f76da1e369/new_application.png)

On the Browse **Microsoft Entra ID** Gallery screen, select the + **Create your own application** button:

![Create your own application ](https://bitwarden.com/assets/6oF8nrPsl7riqg3jWFDk7N/5cf08062f5656e0aee44ea627a2071c5/Create_your_own_application.png)

On the Create your own application screen, give the application a unique, Bitwarden-specific name. Choose the **Non-gallery**option and then select the **Create** button.

![Create Entra ID app](https://bitwarden.com/assets/2fCSl3wr0PPuTYBk9zisXd/0e8754a3163b6560d832306b4b88bb1b/create_entra_app.png)

### Enable provisioning

Select **Provisioning**from the navigation and complete the following steps:

![Select Provisioning](https://bitwarden.com/assets/3FNghuESyQaW6EB4WfANSy/f0a1ef6cae75ccc9412e5f0e1396b5f1/Select_Provisioning.png)

1. Select the + **New configuration** button.
2. In the **Select authentication method** dropdown, select **Bearer authentication**.
3. Enter your SCIM URL ([learn more](https://bitwarden.com/help/microsoft-entra-id-scim-integration/#enable-scim/)) in the **Tenant URL**field.
4. Enter your SCIM API Key ([learn more](https://bitwarden.com/help/microsoft-entra-id-scim-integration/#enable-scim/)) in the **Secret Token**field.
5. Select the **Test Connection**button.
6. If your connection test successfully, select the **Save**button.

## Mappings

During initial setup for the Enterprise Application, navigate to the Enterprise Application, and select **Provisioning** under the **Manage**section of the left-hand menu, and then **Edit Provisioning** at the top.

Bitwarden recommends mappings that differ from Microsoft Entra ID's. Review the mappings below **before** proceeding. The default match on `userName` is mutable, so a later change (such as a rename, marriage, or domain migration) can silently orphan the user's Bitwarden account and trigger a duplicate invite. Incorrect mappings are a common cause of provisioning failure. 

> [!NOTE] Use the table for mappings
> The default mappings will work, but they can break the connection between a user's Entra ID and Bitwarden accounts if that user's email address later changes (for example, due to name change). See [User mapping with object identifiers](https://bitwarden.com/help/microsoft-entra-id-scim-integration/#user-mapping-with-object-identifiers/) below.

### User mapping

If you would like User objects in your directory to synchronize with Bitwarden, you may enable or disable **Provision Microsoft Entra ID Users**. This is enabled by default. Select the **Provision Microsoft Entra ID Users** link to customize the attributes sent to Bitwarden with user objects. The following table features Entra's default mappings; however, Bitwarden strongly recommends using [Bitwarden's recommended mappings](https://bitwarden.com/help/microsoft-entra-id-scim-integration/#user-mapping-with-object-identifiers/).

| **Bitwarden attribute** | **Default AAD attribute** |
|------|------|
| `active` | `Switch([IsSoftDeleted], , "False", "True", "True", "False")` |
| `emails`ª or `userName` | `mail `or `userPrincipalName` |
| `displayName` | `displayName` |
| `externalId` | `mailNickname` |

ª - Because SCIM allows users to have multiple email addresses expressed as an array of objects, Bitwarden will use the `value` of the object which contains `"primary": true`.

### User mapping with object identifiers

User mappings may be more performant if they prioritize mapping on an Entra `objectId` over other attributes. Mapping in this way will preserve the connection to a Bitwarden account if the corresponding Entra ID account's email address changes, for example in the case of a name change. To implement this, make the following changes to your user mapping scheme:

- Map the `externalId` to `objectId` instead of `mailNickname`.
- For the `externalId` to `objectId` mapping, set **Match objects using this attribute** to Yes.
- For the `externalId` to `objectId` mapping, set **Matching precedence** to 1.
- For the `userName` (**customerappsso Attribute**) to `userPrincipalName` or `mail` (**Microsoft Entra ID Attribute**) mapping, set **Matching precedence** to 2.

> [!WARNING] Changing Entra SCIM Mapping ex-post-facto
> If you're implementing this mapping strategy **after users have already been synced to Bitwarden**using SCIM, note that those already-synced users will not have had external IDs set by an Entra ID object ID. For these users, use the [Public API's](https://bitwarden.com/help/api/) `/public/members/{id}` endpoint to set their external IDs.

#### Group mapping

If you would like Group objects in your directory to synchronize with Bitwarden, you may enable or disable **Provision Microsoft Entra ID Groups**. This option is enabled by default. Select the **Provision Microsoft Entra ID Groups** link to customize the attributes sent to Bitwarden with the groups objects if you wish to make changes according to the following table:

| **Bitwarden attribute** | **Default AAD attribute** |
|------|------|
| `displayName` | `displayName` |
| `members` | `members` |
| `externalId` | `objectId` |

### Settings

Under the **Settings**dropdown, choose:

- Whether to send an email notification when failure occurs, and if so, what address to send it to (recommended).
- Whether to **sync only assigned users and groups** or **sync all users and groups**. This setting is modified based your Mapping configuration. For example, if Group mapping is disabled, Groups added to the Enterprise Application will synchronize only the User objects who are members of the Group, and not create the Group in Bitwarden itself. If you choose to sync all users and groups, skip the next step, as your entire directory will be synchronized, depending on your Mapping settings.

## Assign users and groups

Complete this step if you have selected to **sync only assigned users and groups**from the provisioning settings. Select **Users and groups**from the navigation:

![Enterprise application users and groups](https://bitwarden.com/assets/5xXgCDxrB4wVlZmfsKmi2L/cad020d84786fa009a6636b01ce5d918/remove-name-2.png)

Select the + **Add user/group**button to assign access to the SCIM application on a user or group level. The following sections describe how modifying users and groups in Azure will impact their counterparts in Bitwarden:

#### Users

If **Provision Microsoft Entra ID Users** has been enabled in your Mappings, the following actions are taken:

- When a new user is assigned in Azure, the user is invited to your Bitwarden organization.
- When a user who is already a member of your organization is assigned in Azure, the Bitwarden user is linked to the Azure user through their first available matching precedence attribute.

 - Users linked in this way are still subject to the other workflows in this list, however values like `displayName` and `externalId/mailNickname` are not automatically changed in Bitwarden.
- When an assigned user is disabled via the `accountEnabled` property in Azure, the user has their access to the organization [revoked](https://bitwarden.com/help/about-scim/#member-status/).
- When an assigned user is "soft" deleted in Azure, the user has their access to the organization [revoked](https://bitwarden.com/help/about-scim/#member-status/).

 - When the user is permanently deleted in Azure, the user is removed from the organization.
- When an assigned user is removed from the Enterprise application in Azure, the user has their access to the organization [revoked](https://bitwarden.com/help/about-scim/#member-status/).
- When an assigned user is removed from a group in Azure, the user is removed from that group in Bitwarden but remains a member of the organization.

#### Groups

If you have **Provision Microsoft Entra ID Groups** enabled in your Mappings, the following actions are taken:

- When a new group is assigned in Azure, the group is created in Bitwarden. 

 - Group members who are already members of your Bitwarden organization are added to the group.
 - Group members who are not already members of your Bitwarden organization are invited to join.
- When a group that already exists in your Bitwarden organization is assigned in Azure, the Bitwarden group is linked to Azure through the first available matching precedence attribute.

 - Groups linked in this way will have their members synced from Azure.
- When a group is renamed in Azure, it will be updated in Bitwarden as long as the initial sync has been made.

 - When a group is renamed in Bitwarden, it will be changed back to what it's named in Azure. Always change group names Azure-side.

## Start provisioning

Once the application is fully configured, start provisioning by selecting the [play] **Start provisioning**button on the enterprise application's **Provisioning**page:

![Start provisioning](https://bitwarden.com/assets/1oJcKq2shIBPxySuKjaZLV/61bbe111c6e1a140698103ae00874d14/Start_provisioning_.png)

## Finish user onboarding

By default, when your users are provisioned by SCIM they'll be placed into a [Staged status](https://bitwarden.com/help/managing-users/#member-statuses/) from which you can [issue them invitations](https://bitwarden.com/help/managing-users/#invite-staged-members/). This behavior is controllable by the [**Automatically send email invitations**](https://bitwarden.com/help/about-scim/#invite-users-after-provisioning/) setting on the SCIM setup page. However and when you do issue invitations, instruct your users to [accept the invitation](https://bitwarden.com/help/managing-users/#accept/) and, once they have, [confirm them to the organization](https://bitwarden.com/help/managing-users/#confirm/).

> [!NOTE] Invite/Accept/Confirm
> The Invite → Accept → Confirm workflow facilitates the decryption key handshake that allows users to securely access organization vault data.
