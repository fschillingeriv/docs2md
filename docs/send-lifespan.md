---
URL: https://bitwarden.com/help/send-lifespan/
---

# Send Lifespan

Unlike regular vault items and file attachments, Sends are ephemeral. They have a **default lifespan of seven days**and can be set to last for up to 30 days using the [deletion date](https://bitwarden.com/help/send-lifespan/#deletion-date/) option. When a Send reaches its deletion date, it's purged from Bitwarden systems and inaccessible to the sender and recipients.

Different client apps allow you to set additional limitations on access, like an [expiration date](https://bitwarden.com/help/send-lifespan/#expiration-date/) or [maximum access count](https://bitwarden.com/help/send-lifespan/#maximum-access-count/). You can also manually [deactivate or delete](https://bitwarden.com/help/send-lifespan/#manually-deactivate-or-delete/) a Send at any time.

## Deletion date

By default, Sends will automatically be deleted seven days after they are created. Using the **deletion date** option, you can change this to a range of pre-specified options (for example, 1 hour, 1 day, 14 days, 31 days).

The deletion date can be set a **maximum of 31 days from creation**.

### Deletion behavior

When a Send reaches its deletion date:

- For recipients (anyone with the generated link), going to the Send link displays a message stating that the Send does not exist or is no longer available.
- For the sender, a 🗑️ **Pending Deletion** icon appears next to the Send for a few minutes until it's permanently deleted from Bitwarden systems and the sender's **Send** page.

> [!NOTE] Sends have no soft delete.
> Deleted Sends are not sent to or stored in the trash. Once the deletion is confirmed, you will not be able to access the contents of a Send.

## Expiration date

> [!NOTE] Expiration & disable options
> Only available in the web app and desktop app.

By default, Sends will never expire, [but they will be deleted](https://bitwarden.com/help/send-lifespan/#deletion-date/). Using the **Expiration Date** option, you can select from a range of pre-specified options (for example, 1 hour, 1 day, 7 days) or specify a custom timestamp using the date picker (or in the text input in the format `MM/DD/YYYY HH:MM AM/PM`).

### Expiration behavior

When a Send reaches its expiration date:

- For recipients (anyone with the generated link), navigating to the Send link will show a screen reporting that the Send does not exist or is no longer available.
- For the sender, an 🕐 **Expired** icon will appear next to the Send. The Send will remain accessible to the sender until the specified deletion date is reached.

## Maximum access count

By default, a Send can be accessed an unlimited number of times. If you want to limit views, enter a number into the **Maximum access count** field. You can then monitor the number of **views left** below:

![Maximum access count](https://bitwarden.com/assets/0OzPRjLVfEDJ3EIZC90Cp/c309e761f8b8c616808d3321450034a8/Maximum_access_count.png)
*Maximum access count*

> [!TIP] Max Access Count
> The **views left** for maximum access count tallies:
> 
> - For text Sends, the number of times the link has been accessed.
> - For file Sends, the number of times the contents are downloaded.
> - For [shared item Sends](https://bitwarden.com/help/sharing/#share-via-link/), the number of times the link has been accessed.

### Maximum access count behavior

When a Send reaches its specified maximum access count:

- For recipients (anyone with the generated link), navigating to the Send link will show a screen reporting that the Send does not exist or is no longer available.
- For the sender, a ✗ **Max access count reached** icon will appear next to the send. The Send will remain accessible to its sender until the specified deletion date is reached.

## Manually deactivate or delete

To manually deactivate or delete a Send from any Bitwarden app:

### Web app

#### Delete from the web app

To delete a Send from the web app, use the ⋮ options menu to select the 🗑️ **Delete** button:

![Delete Send in web app](https://bitwarden.com/assets/1PiQrX748LtTFXChfAIbFP/84f401203cd34a91e2bde950799f64a5/Delete_Send_in_web_app.png)
*Delete Send in web app*

### Browser extension

#### Delete from browser extensions

To delete a Send from a browser extension, select the 🗑️ **Trash** icon next to the Send you want to delete:

![Delete Send in browser extension ](https://bitwarden.com/assets/74CotzsfAWKjUQkXfuu7zq/3f9283fe779fbf4ff76def59264449de/Delete_Send_in_browser_extension2.png)
*Delete Send in browser extension *

### Desktop

#### Delete from desktop apps

To delete a Send from the desktop app, use the ⋮ options menu to select the 🗑️ **Delete** button:

![Delete Send in desktop](https://bitwarden.com/assets/4IgMnKAEjk16bJdbuUkVeH/795f98163fca72996158f98d984a389a/Delete_Send_in_desktop.png)
*Delete Send in desktop*

### Mobile

#### Delete from mobile apps

To delete a Send from a mobile app, tap the ⋯ options menu and tap the **Delete** option:

![Delete a send on mobile](https://bitwarden.com/assets/4jWcljHXWnKZcSZZmVNyQo/f460782cfec20a6246b9fcab1b4d9d1e/send-delete-mobile.png)
*Delete a send on mobile*

### CLI

#### Disable from the CLI

To disable a Send from the CLI, you will need to use the `edit` command to change the `"disabled":false` key-value pair to `"disabled":true`, for example:

```
bw send get <id> | jq '.disabled=false' | bw encode | bw send edit
```

We recommend reading the [Send from CLI](https://bitwarden.com/help/send-cli/) article for more information.

#### Delete from the CLI

To delete a Send from the CLI, use the `delete` command with the Send's exact unique `id` as an argument:

```
bw send delete <id>
```
