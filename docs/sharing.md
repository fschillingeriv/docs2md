---
URL: https://bitwarden.com/help/sharing/
---

# Share Items

Bitwarden provides two methods for sharing a vault item: add it to a shared folder to give members ongoing access, or create a link that gives anyone temporary access to a copy of the item's contents. This article covers both methods so you can choose which option will best meet the recipient's needs.

- Share with [shared folders](https://bitwarden.com/help/sharing/#using-shared-folders/) to give members of a shared vault access to the original item, controlled by each shared folder's settings.
- Share [via link](https://bitwarden.com/help/sharing/#share-via-link/) to create a Send containing a copy of a vault item. Recipients can view the copy until the link expires, but they can't access or change the original item. Share via link is available on the browser extension, desktop app, and web app.

## Using shared folders

To share items with shared folders, you need to be a member of a [shared vault](https://bitwarden.com/help/about-organizations/). Sharing an item can involve two changes:

- Adding the item to a [shared vault](https://bitwarden.com/help/about-organizations/). This transfers ownership of the item to the vault you're sharing it with.
- Adding the item to one or more [shared folders](https://bitwarden.com/help/about-shared-folders/). The **Access** settings on a shared folder determine who can see the item. If a shared folder has a [Privileged Controls access rule](https://bitwarden.com/help/access-rules/), members must also [request access](https://bitwarden.com/help/request-privileged-access/) before they can use its credentials.

### Share new items

Whether you're **Adding items** to your shared vault or **Importing items** to your shared vault, you can specify who they should be shared with right from the start. You can add or import items to any shared folder that you have the right [permissions](https://bitwarden.com/help/shared-folder-permissions/) for:

### Adding items

To add a new shared item from the web app, browser extension, mobile, or desktop:

1. On the **All items** view of any Bitwarden app, select the + **Add** button and select the desired item type.

> [!TIP] Can also be done from Admin Console
> Organization [owners, admins, and some custom users](https://bitwarden.com/help/user-types-access-control/) can also take this step directly from the **Admin Console** to skip some of the steps in this process.
2. Using the **Vault** dropdown, choose the shared vault you want this item to be owned by.
3. Using the **Shared folders** dropdown, choose the shared folder(s) to share this item with. The **Access** settings set on those shared folders determine who will have access to it.
4. Fill in the rest of the relevant information for the item and select **Save** to complete sharing.

> [!NOTE] Reminder, sharing means org ownership
> **Reminder**: Sharing an item involves giving ownership of it to the shared vault. [Permissions for a shared folder ](https://bitwarden.com/help/shared-folder-permissions/)should be managed by the administrative team, because members with the right level of permission have the ability to alter or delete a shared item. You can tell that an item is owned by the shared vault by the badge next to its name:
> 
> 
> 
> ![Shared folder badge](https://bitwarden.com/assets/2RfEdomFa7fgOexbpHapvf/cee1a8674e8defab8444b45ebfed2513/Shared_item_badge.png)
> *Shared folder badge*

### Importing items

When importing items to Password Manager, you can import them directly to a shared context. If you're importing more than just a few items, we recommend referring to the [Import to a shared vault](https://bitwarden.com/help/import-to-shared-vault/) article.

1. From **All items** view, select **Import**.

> [!TIP] Can also be done from Admin Console
> Organization [owners, admins, and some custom users](https://bitwarden.com/help/user-types-access-control/) can also take this step directly from the **Admin Console** to skip some of the steps in this process.
2. Using the **Vault** dropdown, choose the shared vault you want these items to be owned by.
3. Using the **Shared folder** dropdown, choose the shared folder to add this item to. The **Access** settings set on those Shared folders determine who will have access to it.
4. Choose the **File format** and **Select the import file**.
5. Select **Import**to complete sharing.

> [!NOTE] Reminder, sharing means org ownership
> **Reminder**: Sharing an item involves giving ownership of it to the shared vault. [Permissions for a shared folder ](https://bitwarden.com/help/shared-folder-permissions/)should be managed by the administrative team, because members with the right level of permission have the ability to alter or delete a shared item. You can tell that an item is owned by the shared vault by the badge next to its name:
> 
> 
> 
> ![Shared folder badge](https://bitwarden.com/assets/2RfEdomFa7fgOexbpHapvf/cee1a8674e8defab8444b45ebfed2513/Shared_item_badge.png)
> *Shared folder badge*

### Share existing items

You might find that an item currently owned by you needs to be shared with other members of your shared vault. Items can be added to any shared folder that you have the right [permissions](https://bitwarden.com/help/shared-folder-permissions/) for, from any Bitwarden app:

### Web app

From the web app:

1. In the **All items**view, select the item(s) to share using the checkbox(es).

> [!TIP] Can also be done from Admin Console
> Organization [owners, admins, and some custom users](https://bitwarden.com/help/user-types-access-control/) can also take this step directly from the **Admin Console** to skip some of the steps in this process.
2. Using the action bar, select **Add to Shared folder**:

![Assign to shared folders in bulk](https://bitwarden.com/assets/1u6EPNgAlCnvC9DcmUIosQ/dc20796df6350c58c981e7da60bf0268/Assign_to_Shared_folder.png)
*Assign to shared folders in bulk*
3. On the **Add to Shared folder** pop-up:

 - Use the **Vault** dropdown to choose the shared vault you want this item to be owned by.
 - Use the **Shared folder** dropdown to choose the shared folder(s) to share this item with. The **Access** settings set on those shared folders determine who will have access to it.
4. Select **Assign** to complete sharing.

### More methods for sharing

The previously described method is the most universal and simplified, however there are a few other methods for sharing you may have access to:

- **Share from the Admin Console**: As mentioned previously, organization [owners, admins, and some custom users](https://bitwarden.com/help/user-types-access-control/) can streamline sharing by doing so directly from the Admin Console.
- **Edit an item directly**: If you need to make changes to an individual item prior to sharing it, open the item and, in the **Edit** view, use the **Vault**and **Shared folders** dropdowns to choose who to share it with while you're making the necessary changes:

![Change item ownership](https://bitwarden.com/assets/34zUaUOVRSXEv90fQiq5mD/2fa3e73132906b02de32c3ea14d0de06/Change_item_ownership.png)
*Change item ownership*

### Browser extension

To share an existing item from the browser extension:

1. In the **All items**view, use the ⋮ options menu for the item you want to share and select **Add to shared folder**:

![Browser extension assign to Shared folder](https://bitwarden.com/assets/7t3FoxPnpWGQAEzH1ERVDi/2da511078fe639476ea39a3a25bac490/Browser_extension_assign_to_collections.png)
*Browser extension assign to Shared folder*
2. On the **Add to shared folder** pop-up:

 - Use the **Vault** dropdown to choose the shared vault you want this item to be owned by.
 - Use the **Shared folder** dropdown to choose the shared folder(s) to share this item with. The **Access** settings set on those shared folders determine who will have access to it.
3. Select **Assign** to complete sharing.

### More methods for sharing

There are a few other ways to share an item:

- **Edit an item directly**: If you need to make changes to an individual item prior to sharing it, open the item and, in the **Edit** view, use the **Vault**and **My folders** dropdowns to choose who to share it with while you're making the necessary changes:

![Share while editing on browser](https://bitwarden.com/assets/X73xPwnn5yKQtHhAC8U0H/e620e9042595bbdb1c12bd09a601b305/Share_while_editing_browser.png)
*Share while editing on browser*

### Mobile

To share an existing item from the mobile app:

1. Tap the vault item you want to share so that the **View item**panel is displayed.
2. Tap the ⋮ options menu and choose the **Move to Organization** option.
3. On the **Move to Organization** panel:

 - Use the **Organization** dropdown to choose the organization you want this item to be owned by.
 - Use the **Shared folder**selectors to choose the shared folder(s) to share this item with. The **Access** settings set on those shared folders determine who will have access to it.
4. Tap **Move**to complete sharing.

### More methods for sharing

There are a few other ways to share an item:

- **Edit an item directly**: If you need to make changes to an individual item prior to sharing it, open the item and, in the **Edit** view, use the **Owner**and **Shared fodlers** dropdowns to choose who to share it with while you're making the necessary changes.

### Desktop

To share an existing item from the desktop app:

1. In the **All items**view, select the item(s) you want to share and then select **Add to shared folder** on the action bar:

![Assign to collection on desktop](https://bitwarden.com/assets/1xswcoVXzvNiKuWhkRSSkS/51032a88e821dddb13b586211d285af2/Assign_to_collection_on_desktop.png)
*Assign to collection on desktop*
2. On the **Add to shared folder** pop-up:

 - Use the **Vault** dropdown to choose the shared vault you want this item to be owned by.
 - Use the **Shared folder** dropdown to choose the shared folder(s) to share this item with. The **Access** settings set on those shared folders determine who will have access to it.
3. Select **Assign** to complete sharing.

### More methods for sharing

There are a few other ways to share an item:

- **Edit an item directly**: If you need to make changes to an individual item prior to sharing it, open the item and, in the **Edit** view, use the **Vault** and **Shared folder** dropdowns to choose who to share it with while you're making the necessary changes:

![Share while editing on desktop](https://bitwarden.com/assets/4U6pHkqLgt3miuwFLJ9tkH/1328a9f6198689629074c40b9ce38593/Share_while_editing_on_desktop.png)
*Share while editing on desktop*

### CLI

To move an item, use the command:

```
bw move <itemid> <organizationid> [encodedJson]
```

Where:

- `itemid `represents the item's unique identifier.
- `organizationid` represents the unique identifier of the organization to move the item to.

For more information, please refer to the Bitwarden [CLI documentation](https://bitwarden.com/help/cli/#move/). 

### After items are shared

> [!NOTE] Reminder, sharing means org ownership
> **Reminder**: Sharing an item involves giving ownership of it to the shared vault. [Permissions for a shared folder ](https://bitwarden.com/help/shared-folder-permissions/)should be managed by the administrative team, because members with the right level of permission have the ability to alter or delete a shared item. You can tell that an item is owned by the shared vault by the badge next to its name:
> 
> 
> 
> ![Shared folder badge](https://bitwarden.com/assets/2RfEdomFa7fgOexbpHapvf/cee1a8674e8defab8444b45ebfed2513/Shared_item_badge.png)
> *Shared folder badge*

### Reclaim shared item ownership

To stop sharing an item, you need the [Manage](https://bitwarden.com/help/shared-folder-permissions/) permission for the shared folder(s) an item is stored in and then:

1. Clone the item by using the ⋮ options menu for the item and selecting **Clone**.
2. On the **Add item** panel, use the **Vault**dropdown to select **My vault**. This will ensure the item is cloned into a non-shared context.
3. **Save** the cloned item.
4. Delete the original item by using the ⋮ options menu for the item and selecting **Delete**.

If the item is in a shared folder with a [Privileged Controls access rule](https://bitwarden.com/help/access-rules/), you'll need to request and start access before you clone or delete it. You can't clone or delete a privileged item without an active access session.

[Embedded content]## Share via link

Use **Share via link** to give someone temporary access to a copy of a vault item, while the original item remains in your vault. Share via link creates a [Send](https://bitwarden.com/help/about-send/) containing the item's contents, which you can share through any channel. Share via link is available for [premium users](https://bitwarden.com/help/password-manager-plans/) or members of a paid organization (Families, Teams, or Enterprise). Additionally, organization admins can configure access to this feature using the [Manage Send and share policy](https://bitwarden.com/help/policies/#manage-send-and-share/). 

> [!NOTE] Items you can't share via link
> **Share via link** isn't available for SSH keys, [privileged items](https://bitwarden.com/help/access-rules/), or items in your archive or trash. To share an archived or deleted item, unarchive it or restore it from the trash first. Attachments and passkeys aren't included in the shared item. To share an item in one or more shared folders, you need edit permission for at least one of them.

To share a vault item with one or more people who do not need ongoing access to a shared folder:

1. Select the ⋮ **Options menu** for the item you wish to share, and then select **Share via link**:

![Share with link](https://bitwarden.com/assets/7LURUsVmunZxNFPjWwXAJn/046870955df6a4eb6bd33bd7dd647fda/Share_with_link.png)
*Share with link*
2. Enter the recipient's email address. Use commas to separate emails if sending to more than one recipient:

![Share with link menu](https://bitwarden.com/assets/3vTrnas77a2ZHgWOBu65Xc/cdb80bea159f7075045fa37c44f58481/Share_with_link_menu.png)
*Share with link menu*
3. Configure the share rules:

 - **Link expires after**: Choose how long the link stays valid.

> [!NOTE] Recipient keeps anything they copy
> The expiration date only affects the share link itself. If the recipient saved the shared vault item while the link was valid, they will still have it after the link expires.
 - **One time share**: Allow the link to be opened only once.
4. Once you are ready to share the link, select **Copy** **link** and paste it into your preferred channel of communication. Previously generated links will appear in the **Active links** list.

### Edit a vault item share

After you create a link, you can edit it to change its settings or add options:

1. Navigate to the **Send** page and select the shared vault item.
2. Select **Edit:**

![Edit share item](https://bitwarden.com/assets/600zyY8mC5Y6lqFJzIadlR/b832c5f1a7a0695539ee078178520de3/edit_share_item.png)
*Edit share item*

When editing a vault item share, you may configure additional settings for the share link:

- **Maximum access count**: Configure the number of times the link can be accessed.
- **Hide my email address from recipients**: Selecting this option will hide the sender's email address when the recipient opens the share link.
- **Private note**: Add any additional private notes to the Send.

> [!NOTE] Shared copies don't update
> **Share via link** sends a copy of the item as it existed when the link was created. Later edits to the original won't update the recipient's copy.

### Receive an item from a shared link

When you receive a shared item link:

1. Open the link, enter your email, and select **Send code**. Your email must match one the sender entered in order to receive a code.

![Enter email to verify](https://bitwarden.com/assets/4TYGXZJtn13F7PZzULJ5IY/d3fc9be6b3c299f7ffa002c2472b8685/enter_email_receive_send.png)
*Enter email to verify*
2. After you receive the code, enter it into the **Verification code** field.
3. After your code is verified, you can copy the item's contents to use, or paste them into a new item in your vault for long-term storage.

![Share with link content](https://bitwarden.com/assets/7g7mG243hYSCQDrmUMP6dv/7d7f8594e7cdd233b30920af1d8a9eba/Share_with_link_content.png)
*Share with link content*
