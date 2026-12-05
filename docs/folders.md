---
URL: https://bitwarden.com/help/folders/
---

# My Folders

Using **My folders** is a great way to make your vault items easy to find by organizing them into related groupings. Any vault item can be added to a folder, including [items shared with you from an organization's shared vault](https://bitwarden.com/help/sharing/). 

If you have access to a shared vault, it's important to know that **My folders** only organizes vault items **for you** personally; other members can set up different folder layouts. In addition, [shared folders](https://bitwarden.com/help/about-shared-folders/) act differently than **My folders**.

> [!NOTE] Folders deleted items 
> Items added to a folder still appear in your vault when you view **All items**, and deleting a folder **will not** delete the items in that folder. Deleting a folder is permanent, and the folder cannot be recovered once deleted.

## Create a folder

Folders can be created, renamed, and deleted from any Bitwarden client application

### Web vault

To create a folder, navigate to **My folders**and select + **Add**, then enter a name for the folder in the dialog that opens:

![New folder](https://bitwarden.com/assets/4Da1qxe1QppsFid6Ul1bQO/5cb88849a188cfa33053716727e8f726/2026-11-11_15-56-43.png)
*New folder*

Once created, you can rename a folder at any time using its [pencil-square] **Edit** icon, which opens an edit dialog. You can edit one folder at a time. To delete a folder, select **Delete** from the edit dialog, the folder's options menu, or the table, and confirm when prompted. To delete several folders at once, select them and use the batch bar:

![Edit or delete a folder](https://bitwarden.com/assets/1aG4313JkmkBvot45gZvEr/fe8f14b2a431d64316dfcb8777bbccc9/2026-11-11_15-56-431.png)
*Edit or delete a folder*

### Browser extension

To create a folder, select + **Add** **item** and choose **New folder**from the menu:

![Browser extension new folder](https://bitwarden.com/assets/1aPQBd9bT7uUf20Y1fZwSB/060a1b517f2064039c881d3af3b3aff2/Browser_extension_new_folder.png)
*Browser extension new folder*

Once created, you can rename or delete a folder at any time from the ⚙️ **Settings** → **Vault** **Options** → **My folders** menu.

### Desktop

To create a folder, navigate to **My folders** and select + **Add folder**:

![Add a folder on desktop](https://bitwarden.com/assets/7nyGNVTPr4q0NTflZmuMrg/d6a1072be0039046f0f3a546259e4d39/Add_a_folder_desktop.png)
*Add a folder on desktop*

Once created, you can rename or delete a folder at any time.

### Mobile

To create a folder, tap the ⚙️ **Settings** menu, tap the **Vault**option, and tap the **My folders** option. Tap the + **Add** icon to add a folder. Once created, you can rename a folder from the same menu by tapping the folder, or delete the folder using the ⋮ menu:

![Folders on mobile](https://bitwarden.com/assets/6IwzXSJHGmSeU7oIy4z8kZ/95620b58758e50fa0e8e22a65f2bfa15/2025-01-21_15-26-07.png)
*Folders on mobile*

### CLI

To create a folder, use the command:

```
bw create folder <foldername>
```

You can edit an existing folder using `bw edit <folderId>` and delete one using `bw delete folder <folderId>`. For more information, please refer the the Bitwarden [CLI documentation](https://bitwarden.com/help/cli/).

Deleting a folder will not delete any vault items included in it and will not delete other folders that are nested into it or their contents. The folder itself, however, will be permanently deleted. Folders that were nested under it will no longer nest; see Nested folders below.

> [!NOTE] My folders and shared folders
> If you're a member of a shared vault, you can filter your items by **Shared folders** as well as by My folders.
> 
> There are similarities between My folders and shared folders. **My folders organize your personal vault** (but can include [shared items](https://bitwarden.com/help/sharing/)) and are unique to you, while shared folders are shared with other members of a shared vault.

### Nested folders

Folders can be "nested" in order to logically organize them within your vault. There is no limit to the depth with which you can nest folders, but creating too many levels may interfere with your vault's interface.

> [!NOTE] Searching inside folders 
> Searching inside a "parent" folder will not include items in folders nested inside it as potential search results. For more information, see [search your vault](https://bitwarden.com/help/searching-vault/).

To create a nested folder, select + **Add** a new folder. In the dialogue, use the **Nest folder under** option to create the nested folder. 

![Nested folder](https://bitwarden.com/assets/1wL6Ic2z7gVUvYVK2WKZZN/bd20576263b5c9ae8f73d0478d50e7cd/Nested_folder.png)
*Nested folder*

Renaming or deleting a parent folder doesn't change the folders nested under it. Because a nested folder is matched to its parent by name, a folder named `Finance/Analysis` stops nesting if you rename or delete Finance, and its full name is displayed instead. To nest it again, rename it to match the parent folder's new name, or create a folder with the original parent name.

## Browse My folders

In the web app, the **My folders** page lists your top-level folders. If a folder has other folders nested inside it, its subtitle shows how many folders are nested underneath it.

Select a folder to see the folders nested inside it, shown as cards at the top of the page. You can keep selecting folders to move further down, and use the breadcrumbs at the top of the page to move back up.

Each vault item can be in only one folder.

## Move items to a folder

Once you have created a folder, there are a few ways to move items to it:

### Web vault

From the web vault, you can either:

- Navigate to the **Edit**item screen, select your new folder from the **My folders** dropdown and **Save** your item:

![Move item to a folder](https://bitwarden.com/assets/4VfciDIbEZZFAG1AXbRf3S/ff80713d3dac82617f15f2cd16a1fd0c/Move_item_to_a_Folder.png)
*Move item to a folder*
- Navigate to the **All items** view, select the items you want to move, and use the action bar to select the📁 **Add to folder** button. On the move selected dialog box, choose the folder you want to move the item(s) to:

 

![Move items to a folder](https://bitwarden.com/assets/6y6DNEI3xUKBh7BnKyNNur/d9804a9a64ee0381eca54c08607d1a26/Move_items_to_a_Folder.png)
*Move items to a folder*

### Browser extension

Open the vault item you want to move, select the **Edit** button, use the **My folders** dropdown to choose a folder, and select **Save**when you're done:

![Move item to a folder browser extension](https://bitwarden.com/assets/6b8EOCtuuHmulnNQNJmWWk/cfb1b82bf0433e818391fb6e6fccccbf/move_item_to_a_folder_browser.png)
*Move item to a folder browser extension*

### Desktop

Select ⋮ **Edit** for the item you want to move. Select your new folder from the **My folders** dropdown and **Save** your item:

![Add an item to a folder desktop](https://bitwarden.com/assets/63jzyM75IRzhAbw5nNzMHx/1a23717fe5e34c34e05d3674b600466f/Add_an_item_to_a_folder_desktop.png)
*Add an item to a folder desktop*

### Mobile

Open the vault item you want to move, tap the **My folders** dropdown, and choose the folder to move the item to:

![Move item to a folder on mobile](https://bitwarden.com/assets/169hAtd0PhW3BcYlSPy6vn/2618596e36941b06dabcb766327b664b/2025-01-22_09-44-03.png)
*Move item to a folder on mobile*

### CLI

Use the `bw edit` command to manipulate the `folderId` attribute of the vault item JSON object, as in the following example:

```
bw get item 7ac9cae8-5067-4faf-b6ab-acfd00e2c328 <Markdown id="7j5zoKrVKfAeuwXSrKN6Y3" />
 bw edit item 7ac9cae8-5067-4faf-b6ab-acfd00e2c328
```

> [!NOTE] Cli folders tip
> Using `edit` will require you to:
> 
> - Use the `get` command with the exact `id` of the item you want to edit.
> - Know the exact `folderId` of the folder you want to move it to.
> - Manipulate the JSON object (specifically, the `folderId` attribute) with a [command-line JSON processor like jq](https://stedolan.github.io/jq/).
> - Use the `encode` command to encode changes to the JSON object.
> 
> If you are unfamiliar with using any of these parts, please refer to the Bitwarden [CLI documentation](https://bitwarden.com/help/cli/).

> [!NOTE] Organization sharing and folders 
> Items [shared with you from an organization](https://bitwarden.com/help/sharing/) can be added to your folders, and doing so will only impact how the item appears in your personal vault (for example adding an item to a folder won't give anyone access to that folder, or change whether it's in a folder in their personal vaults).
