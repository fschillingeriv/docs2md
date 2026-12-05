---
URL: https://bitwarden.com/help/add-shared-folders/
---

# Add Shared Folders

Create [shared folders](https://bitwarden.com/help/about-shared-folders/) from the Password Manager web app or Admin Console. Your ability to create shared folders depends on your member role and your organization's [shared folder settings](https://bitwarden.com/help/shared-folder-settings/).

To create a shared folder:

1. Log in to the Bitwarden web app, select + **Add**, and choose **Shared folder**from the dropdown:

![Add a shared folder](https://bitwarden.com/assets/3rq5lVSQlvNT9gu2M2bCbk/259ead107d2318e22cb2d767d0683200/2026-10-05_15-37-37.png)
*Add a shared folder*
2. In the **New shared folder**panel:

 - Give your shared folder a **Name**.
 - Choose the **Organization** it should belong to.
 - Optionally, select a shared folder to nest this one under. Shared folders can be nested to logically organize them for display purposes only.

![Nested shared folder](https://bitwarden.com/assets/4WE9iu5h5WwMh2hTbMV0Q6/884f63f971dfff07c1a46d092041e6af/2026-10-05_15-27-35.png)
*Nested shared folder*
3. In the **Edit access**tab, [assign access to any existing members or groups](https://bitwarden.com/help/assign-users-to-shared-folders/). For each selection, assign the appropriate level of [permission](https://bitwarden.com/help/shared-folder-permissions/). As the creator of the shared folder, you will have the **Can manage**permission.
4. Select **Save** to finish creating your shared folder.

> [!TIP] External ID (Org Entities)
> The **External Id** field is only relevant if you are using [Directory Connector](https://bitwarden.com/help/directory-sync/) and will be visible in the dialogue when configured using [SCIM](https://bitwarden.com/help/about-scim/), Directory Connector, or the API.

Once created, you can edit, change who has access to, or delete a shared folder by selecting **Shared folders** from your menu bar and selecting the shared folder you want to edit

![Edit a shared folder](https://bitwarden.com/assets/3CBN5Em0nHhMdzbzPWoLJe/2e38525dffec235853b4a10fddfc1c8b/Edit_a_shared_folder.png)
*Edit a shared folder*

Deleting a shared folder **won't delete any vault items included in it**. The shared folder itself, however, will be permanently deleted.

## Next steps

- [Learn the basics](https://bitwarden.com/help/about-shared-folders/) of how shared folders work.
- [Share items with members](https://bitwarden.com/help/sharing/) through your new shared folder.
- [Assign groups and members](https://bitwarden.com/help/assign-users-to-shared-folders/) access to your new shared folder.
- [Configure the permissions](https://bitwarden.com/help/shared-folder-permissions/) your groups and members have to the shared folder.
- [Configure shared folder settings](https://bitwarden.com/help/shared-folder-settings/) for your organization.
