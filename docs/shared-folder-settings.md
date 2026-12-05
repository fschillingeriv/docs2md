---
URL: https://bitwarden.com/help/shared-folder-settings/
---

# Shared Folder Settings

[Shared folder](https://bitwarden.com/help/about-shared-folders/) settings are a set of organization-wide rules that interact directly with [member roles](https://bitwarden.com/help/user-types-access-control/) and [shared folder permissions](https://bitwarden.com/help/shared-folder-permissions/) to allow or limit certain actions for certain user populations. These settings can only be set by an organization owner from the Admin Console's **Settings **→ **Organization info** view.

> [!NOTE] Roles, settings, and permissions overview
> These member permissions work together to determine access:
> 
> - [Member roles](https://bitwarden.com/help/user-types-access-control/) define who can do organization-level actions.
> - [Shared folder settings](https://bitwarden.com/help/shared-folder-settings/) specify which member roles can create, manage, or delete shared folders **across the entire organization**.
> - [Shared folder permissions](https://bitwarden.com/help/shared-folder-permissions/) control what actions a specific user or group can take **within a single shared folder**.

## Available settings

### Allow owners and admins to manage all shared folders and items from the Admin Console

This option interacts with the [owner and admin member roles](https://bitwarden.com/help/user-types-access-control/) to determine whether that user population has automatic access to all shared folders, and therefore all items, in your organization.

| **On** | When on, owners and admins gain the equivalent of the [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) for all shared folders in your organization. Functionally, this means that owners and admins can alter or remove any shared folder, alter or remove the items in any shared folder, alter or remove the groups and members assigned to any shared folder, and alter the shared folder permissions assigned to any group or member for any shared folder. This does not include access to active users' [My Items](https://bitwarden.com/help/my-items/) if your organization uses the[ Centralize organization ownership](https://bitwarden.com/help/policies/#centralize-organization-ownership/) policy. |
|------|------|
| **Off** | When off, shared folders can only be managed in the above manner by members with the [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) specifically assigned to them. Owners and admins will only have access to shared folders to which they have permissions directly assigned. This does not prevent owners and admins from exporting all organization owned data, excluding organization member's individual [My Items](https://bitwarden.com/help/my-items/) locations. To prevent the possibility of orphaned shared folders, an **Add Access**badge will be displayed in the Shared folders view for any shared folder that does not have a member with [Manage shared folder](https://bitwarden.com/help/user-types-access-control/) permission. Owners and admins will **temporarily** gain access to these shared folders until they assign a member that permission. |

> [!TIP] Using flexible shared folders option 2
> Turning this setting on is suited for you if, for example, your IT team requires access to all vault items associated with your organization for regular auditing.

### Restrict shared folder creation to owners and admins

This option interacts with the [owner and admin member roles](https://bitwarden.com/help/user-types-access-control/) to determine whether **only** that user population has the ability to create shared folders.

| **On** | When on, only owners and admins can create shared folders. This user population will be required to create your organization's shared folder structure on behalf of your users, but can assign individual users to manage the items and people in those shared folders once created. |
|------|------|
| **Off** | When off, members with any role can create shared folders for themselves and their team. Members who create a shared folders will automatically have [Manage](https://bitwarden.com/help/user-types-access-control/) permission over that shared folder. |

> [!TIP] Manage shared folder permission
> Even if turned **on**, any user can still be granted [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) for a shared folder so that they can manage its members and contents once created.

### Restrict shared folder deletion to owners and admins

This option interacts with the [owner, admin, and certain custom member roles](https://bitwarden.com/help/user-types-access-control/) to determine whether **only** that user population has the ability to delete shared folders. When on, this option also has downstream impact on the [Manage](https://bitwarden.com/help/user-types-access-control/) permission. 

| **On** | When on, only owners, admins, and custom role members with the **Delete any shared folder** permission can delete shared folders. Functionally, this option supersedes the ability to delete a shared folder that would have been granted to members with the [Manage](https://bitwarden.com/help/user-types-access-control/) permission. |
|------|------|
| **Off** | When off, members with any role can delete shared folders provided they have [Manage](https://bitwarden.com/help/user-types-access-control/) permission over the shared folder they'd like to delete. |

### Restrict item deletion to members with the Manage permissions

This option interacts with the [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) to determine whether **only**that user population has the ability to delete items. When off, this option also has downstream impact on the [Can edit permissions](https://bitwarden.com/help/shared-folder-permissions/). 

| **On** | When on, only users with the [Manage](https://bitwarden.com/help/user-types-access-control/) permission will be able to delete shared folder items. |
|------|------|
| **Off** | When off, users with [Can edit and Can edit, hidden passwords](https://bitwarden.com/help/shared-folder-permissions/) permissions will also have the ability to delete shared folder items. |
