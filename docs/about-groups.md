---
URL: https://bitwarden.com/help/about-groups/
---

# Member Groups

Groups relate together individual members and provide a scalable way to assign access to and [permissions](https://bitwarden.com/help/user-types-access-control/#permissions/) for specific [shared folders](https://bitwarden.com/help/about-shared-folders/). When [onboarding new members](https://bitwarden.com/help/managing-users/), add them to a group to have them automatically inherit that group's configured permissions.

> [!NOTE] Groups available to teams and enterprise organizations
> Groups are available to [Teams and Enterprise organizations](https://bitwarden.com/help/about-organizations/#types-of-organizations/).

### Using groups

Organizations can designate access to [shared folders](https://bitwarden.com/help/about-shared-folders/) based on member groups, rather than individual members. These relationships provide a deep level of access control and scalability to sharing resources. 

One common group-shared folder methodology is to create **Groups by Department** and **Shared folders by Function**.

Other common methodologies include **Shared folders by Vendor or System** (for example, members in an **Engineering** group are assigned to a **AWS Credentials** shared folder) and **Groups by Locality** (for example, members are assigned to a **US Employees** group or **UK Employees** group).

## Create a group

Organization [admins (or higher)](https://bitwarden.com/help/user-types-access-control/) and [provider users](https://bitwarden.com/help/provider-users/#provider-user-types/) can create and manage groups. To create a group:

1. Log in to the Bitwarden [web app](https://bitwarden.com/help/getting-started-webvault/) and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Navigate to **Groups** and select the + **New group** button:

![Create a group](https://bitwarden.com/assets/FefJG4qBRiWkTzsxBKfm6/cb530424f2ae7a583cb2ccd59771785e/2026-10-05_10-56-34.png)
*Create a group*
3. On the **New group** tab, give your group a **Name.**

> [!TIP] External ID (Org Entities)
> The **External Id** field is only relevant if you are using [Directory Connector](https://bitwarden.com/help/directory-sync/) and will be visible in the dialogue when configured using [SCIM](https://bitwarden.com/help/about-scim/), Directory Connector, or the API.
4. On the **Members**tab, assign members to the group.
5. On the **Shared folders**tab, assign shared folders to group. For each shared folder, select the desired [permissions](https://bitwarden.com/help/user-types-access-control/#permissions/):

![Set up a group](https://bitwarden.com/assets/1NP5OrGCAVOZmkxfGjhU2h/1924162fa1802bef9b86731b1213c86c/2026-10-05_11-07-36.png)
*Set up a group*

Permissions can designate that members can either view-only or edit items in the shared folder, as well as whether they can manage access to the shared folder and whether [passwords are hidden](https://bitwarden.com/help/user-types-access-control/#permissions/).
6. Select **Save** to finish creating your group.

### Edit member assignments

Once your groups are created and configured, add members to them:

1. In the Admin console, open the **Groups** view.
2. For the group you want to edit, use the ⋮ **Options menu** to select **Members**.
3. Add or remove members from the group and select **Save**

> [!NOTE] Admins require collection access
> If the **Allow owners and admins to manage all shared folders and items from the Admin Console** option is disabled, administrators are unable to add themselves to a group. However, they can add other administrators to a group. Learn more about [shared folder settings](https://bitwarden.com/help/collection-management/#collection-management-settings/).

### Edit shared folder assignments

If you want to change the [shared folders](https://bitwarden.com/help/about-shared-folders/) or [permissions](https://bitwarden.com/help/user-types-access-control/#permissions/) assigned to a group:

1. In the Admin console, open the **Groups** view.
2. For the group you want to edit, use the ⋮ options menu to select **Shared folders**.
3. Add, remove, or change shared folder permissions from the group and select **Save.**
