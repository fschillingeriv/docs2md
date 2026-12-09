---
URL: https://bitwarden.com/help/assign-users-to-shared-folders/
---

# Assign Users to Shared Folders

When you [create a shared folder](https://bitwarden.com/help/add-shared-folders/), you can assign access to existing [groups](https://bitwarden.com/help/about-groups/) or members. You can, at any time, modify who has access to a shared folder from the Password Manager web app:

1. In the web app, open the shared folder and select the ⋮ **Options menu** to see your options:

![Edit a shared folder](https://bitwarden.com/assets/3CBN5Em0nHhMdzbzPWoLJe/2e38525dffec235853b4a10fddfc1c8b/Edit_a_shared_folder.png)
*Edit a shared folder*
2. Select **Edit access**.
3. In the **Edit access** view, you can:

 - Grant additional [groups](https://bitwarden.com/help/about-groups/) or members access, including what [level of permission](https://bitwarden.com/help/shared-folder-permissions/) they have.
 - Change the [level of permission](https://bitwarden.com/help/shared-folder-permissions/) associated with a [group](https://bitwarden.com/help/about-groups/) or member that can already access the shared folder.
4. Select **Save**.

> [!TIP] Bulk manage shared folders
> **Bulk-management**: Users with access to the Admin Console can bulk-manage access to shared folders from the **Shared folders** view using the options ⋮ menu:
> 
> ![Bulk manage shared folders](https://bitwarden.com/assets/42edJRnvap8xiBpURskIVI/60898d676f58ef904d6d1299d81cf4a6/2026-10-05_16-01-17.png)

> [!WARNING] Make sure members have Privileged Controls license when added to a shared folder
> If a shared folder has a [Privileged Controls access rule](https://bitwarden.com/help/access-rules/), make sure each member you assign has a [Privileged Controls license](https://bitwarden.com/help/about-privileged-controls/#assign-members-a-privileged-controls-license/). Without one, they can't request access to its items. Members you give the **Manage** permission also become [approvers](https://bitwarden.com/help/grant-privileged-access/) for the shared folder's access requests.

## Assign access to unmanaged shared folders

> [!NOTE] Only applies if 'Owner/Admin Manage All' setting is off.
> The following only applies if the [Allow owners and admins to manage all shared folders and items from the Admin Console](https://bitwarden.com/help/collection-management/#allow-owners-and-admins-to-manage-all-collections-and-items-from-the-admin-console/) setting is **off.** If this setting is **on** in your organization:
> 
> - [Owners, admins, and custom role members](https://bitwarden.com/help/user-types-access-control/) with the **Edit any shared folder**permission can always, rather than temporarily, modify access to a shared folder from the **Shared folder** view.
> - The **Add Access** badge and tab described below will not appear.

Shared folders should always have at least one assigned member with the **Manage**[ permission](https://bitwarden.com/help/shared-folder-permissions/). Under certain circumstances, for example when a managing member leaves your organization, shared folders can end up without a member with that level of permission. For a shared folder with an [access rule](https://bitwarden.com/help/access-rules/) that requires approval, this also means no one can approve its access requests.

When this occurs, [owners, admins, and custom role members](https://bitwarden.com/help/user-types-access-control/) with the **Edit any shared folder**permission will temporarily gain management capabilities for these shared folders through the **Add Access** tab of the **Shared folders**view:

![Add access to un-managed shared folders](https://bitwarden.com/assets/1Nqn29nNIkKtb5HfWkfcWK/5838b604ed055a077bc2199c869b477a/2026-10-13_16-26-03.png)
*Add access to un-managed shared folders*

Using the steps described previously in this article, owners, admins, and permitted custom role members should assign a new member with **Manage**[permission](https://bitwarden.com/help/shared-folder-permissions/). Once done, the assigner will lose management capabilities for that shared folder and the **Add Access** label is removed.

## Next steps

- [Learn about shared folders](https://bitwarden.com/help/about-shared-folders/) at a conceptual level.
- [Create a shared folder](https://bitwarden.com/help/add-shared-folders/) that you can add shared items to.
- [Share items with members](https://bitwarden.com/help/sharing/) through your new shared folder.
- [Configure the permissions](https://bitwarden.com/help/shared-folder-permissions/) your groups and members have to the shared folder.
- [Configure management settings](https://bitwarden.com/help/shared-folder-settings/) for your organization.
