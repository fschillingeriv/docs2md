---
URL: https://bitwarden.com/help/shared-folder-permissions/
---

# Shared Folder Permissions

Shared folder permissions determine what a [group](https://bitwarden.com/help/about-groups/) or member can do with items in a particular shared folder, like modifying items or changing who has access.

> [!NOTE] Roles, settings, and permissions overview
> These member permissions work together to determine access:
> 
> - [Member roles](https://bitwarden.com/help/user-types-access-control/) define who can do organization-level actions.
> - [Shared folder settings](https://bitwarden.com/help/shared-folder-settings/) specify which member roles can create, manage, or delete shared folders **across the entire organization**.
> - [Shared folder permissions](https://bitwarden.com/help/shared-folder-permissions/) control what actions a specific user or group can take **within a single shared folder**.

## Assign permissions

Shared folder permissions are set when a member or group is first [assigned to a shared folder](https://bitwarden.com/help/assign-users-to-shared-folders/). Depending on [member roles](https://bitwarden.com/help/user-types-access-control/) and [shared folder settings](https://bitwarden.com/help/shared-folder-settings/), three types of users can update permissions:

- Any member with the **Manage** permission within a shared folder can alter the permissions assigned to groups and members for that same shared folder.
- [Custom role](https://bitwarden.com/help/user-types-access-control/#custom-roles/) members granted the **Edit any shared folder** permission can alter the permissions assigned to groups and members for any shared folder.
- All owners and admins can alter permissions for any shared folder if the **Owners and admins can manage all shared folders and items from the Admin Console** setting is turned on.

To review or update shared folder permissions:

1. Open the shared folder in your vault.
2. Select the ⋮ **Options menu** next to the shared folder's name.
3. Select **Edit access**:

![Edit a shared folder](https://bitwarden.com/assets/3CBN5Em0nHhMdzbzPWoLJe/2e38525dffec235853b4a10fddfc1c8b/Edit_a_shared_folder.png)
*Edit a shared folder*
4. From the **Permission** dropdown menu, choose a permission level for that group or member.
5. Select **Save**.

> [!TIP] Check shared folder access via member access report
> Enterprise organizations can review the [Member access report](https://bitwarden.com/help/reports/#member-access/) to learn which shared folder(s) members have access to, their level of permission within each, and more.

## Permissions

You can set permissions for an individual member or an entire [group](https://bitwarden.com/help/about-groups/), unlike [member roles](https://bitwarden.com/help/user-types-access-control/), which are set for each member individually. Members and groups receive the **View items** permission by default, and if a member has one permission individually and another through a group, the **member-level permission overrides the group-level one**.

If a shared folder has a [Privileged Controls access rule](https://bitwarden.com/help/access-rules/), these permissions still apply, but members, including owners and admins, must request and start access to an item before they can view its credentials, autofill, edit, or delete it. The following table lists what each permission allows, and when shared folder settings or member roles affect it:

| **Action** | **View items** | **View items, hidden passwords** | **Edit items** | **Edit items, hidden passwords** | **Manage** |
|------|------|------|------|------|------|
| View shared items in an assigned shared folder | ✓ | ✓ | ✓ | ✓ | ✓ |
| View shared items’ [hidden fields](https://bitwarden.com/help/custom-fields/) in an assigned shared folder | ✓ | [close] | ✓ | [close] | ✓ |
| Can autofill shared items, including [hidden fields](https://bitwarden.com/help/custom-fields/) *Hidden fields limit but don't prevent access. Treat hidden passwords as shared credentials. | ✓ | ✓ | ✓ | ✓ | ✓ |
| Add items to an assigned shared folder | [close] | [close] | ✓ | ✓ | ✓ |
| Add items in an assigned shared folder to a different shared folder | [close] | [close] | ✓ | ✓ | ✓ |
| Edit items in an assigned shared folder | [close] | [close] | ✓ | ✓ | ✓ |
| Edit hidden fields in an assigned shared folder | [close] | [close] | ✓ | [close] | ✓ |
| Remove items from an assigned shared folder | [close] | [close] | ✓ | [close] | ✓ |
| Delete items from an assigned shared folder | [close] | [close] | ✓ if the **Restrict item deletion to members with the Manage permission**[setting](https://bitwarden.com/help/collection-management/#restrict-item-deletion-to-members-with-the-manage-collection-permissions/) is turned off | ✓ if the **Restrict item deletion to members with the Manage permission**[ setting](https://bitwarden.com/help/collection-management/#restrict-item-deletion-to-members-with-the-manage-collection-permissions/) is turned off | ✓ |
| Delete an assigned shared folder | [close] | [close] | [close] | [close] | ✓ *The **user** [member role](https://bitwarden.com/help/user-types-access-control/#default-roles/) cannot delete an assigned shared folder when the **Restrict shared folder deletion to owners and admins**[setting](https://bitwarden.com/help/collection-management/#restrict-collection-deletion-to-owners-and-admins/) is turned on. |
| Manage member and group access to an assigned shared folder | [close] | [close] | [close] | [close] | ✓ |
| Approve, deny, or revoke access requests for items in an assigned shared folder with an [access rule](https://bitwarden.com/help/access-rules/) | [close] | [close] | [close] | [close] | ✓ |
| Nest a shared folder under another shared folder | [close] | [close] | [close] | [close] | ✓ Owners and admins automatically inherit this permission if the **Allow owners and admins to manage all shared folders and items from the Admin Console** [setting](https://bitwarden.com/help/collection-management/#allow-owners-and-admins-to-manage-all-collections-and-items-from-the-admin-console/) is turned on, as do [custom users](https://bitwarden.com/help/user-types-access-control/#custom-roles/) with the **Manage any shared folder** permission. |
| Export data from an assigned shared folder | [close] | [close] | [close] | [close] | ✓ |

> [!NOTE] Export org data
> The following [member roles](https://bitwarden.com/help/user-types-access-control/) can [export shared vault data](https://bitwarden.com/help/export-shared-vaults/) even if they do not have the **Manage** permission:
> 
> - Owner
> - Admin
> - Custom role with the **Access import/export** permission

> [!WARNING] Hidden Passwords
> **Hidden passwords permissions**: Users may still use passwords via autofill. While hiding passwords prevents easy copy-and-paste, it does not completely prevent user access to this information. Treat hidden passwords as you would any shared credential.

## Next steps

- [Learn about shared folders](https://bitwarden.com/help/about-shared-folders/) at a conceptual level.
- [Create a shared folder](https://bitwarden.com/help/add-shared-folders/) that you can add shared items to.
- [Share items with organization members](https://bitwarden.com/help/sharing/) through your new shared folder.
- [Assign groups and members](https://bitwarden.com/help/assign-users-to-shared-folders/) access to your new shared folder.
- [Configure shared folder settings](https://bitwarden.com/help/shared-folder-settings/) for your organization.
