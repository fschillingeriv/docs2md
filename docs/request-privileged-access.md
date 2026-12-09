---
URL: https://bitwarden.com/help/request-privileged-access/
---

# Request Privileged Access

When your shared vault uses [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/), some items will be visible in your vault, but their **credentials, like usernames and passwords, will be unavailable until access is granted**. After you [request access](https://bitwarden.com/help/request-privileged-access/#1-request-access/) and it's [granted](https://bitwarden.com/help/grant-privileged-access/), you can view and use them:

![Privileged item](https://bitwarden.com/assets/5PKHwssym03Thf3r541YUI/56f597f1ea90123058c9dc0071040710/2026-11-03_09-33-39.png)
*Privileged item*

## Identify privileged items

Any item in a [shared folder](https://bitwarden.com/help/about-shared-folders/) that has an [access rule](https://bitwarden.com/help/access-rules/) applied to it is considered a privileged item. Every item in that shared folder follows the same rule. The web app and browser extension show which items are privileged:

### Web app

In the web app, [privileged items show a status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/) in the vault's **Controlled access** column. A 🔑 **Privileged** badge means you can request access:

![Privileged item in your web vault](https://bitwarden.com/assets/4P5fNuH610zRWOn75bgaS4/21e3c693a5959d9d89074d5b257fc448/2026-11-03_09-44-56.png)
*Privileged item in your web vault*

Items without a rule do not display any status in that column. 

> [!TIP] Filtering for privileged items.
> You can use the **Controlled access** selector to filter for privileged items by [status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/).

Alternatively, open an item to view it. If you see 🔑 **You can request access** where you'd typically expect credentials like a username or password, that item is subject to access rules:

![Request access to a privileged item with the web app](https://bitwarden.com/assets/4Ad2e348SGLV9JRCRVSNpq/e163460d843fdbae0cab978179aad7b6/2026-11-03_09-33-39.png)
*Request access to a privileged item with the web app*

### Browser extension

In the browser extension, privileged items show a 🔒 **Lock** icon next to the item's name:

![Privileged item in your browser vault](https://bitwarden.com/assets/1uN1CtR0bw2FB7Q8b0FdO4/447c65d6bd04145542256d2c2336dfa5/Privileged_item_in_your_browser_vault.png)
*Privileged item in your browser vault*

> [!TIP] Filtering for privileged items.
> You can use the **Controlled access** selector to filter for privileged items by [status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/).

Alternatively, open an item to view it. If you see 🔑 **You can request access** where you'd typically expect credentials like a username or password, that item is subject to access rules:

![Request access to a privileged item with the web app](https://bitwarden.com/assets/7vgICHB4kFNKICrs6vM7Lc/956d06590144ad2b4e56d68a87bcd19f/Request_access_to_a_privileged_item_with_the_browser_extension.png)
*Request access to a privileged item with the web app*

> [!NOTE] Privileged items not present in other clients
> Privileged items do not appear in the other Bitwarden clients, mobile apps, desktop, and CLI.

## Get access to a privileged item

### 1. Request access

To request access to a privileged item:

1. In the web app or browser extension, open the item and select **Request access**:

![Request access to a privileged item with the web app](https://bitwarden.com/assets/4Ad2e348SGLV9JRCRVSNpq/e163460d843fdbae0cab978179aad7b6/2026-11-03_09-33-39.png)
*Request access to a privileged item with the web app*

![Request access to a privileged item with the web app](https://bitwarden.com/assets/7vgICHB4kFNKICrs6vM7Lc/956d06590144ad2b4e56d68a87bcd19f/Request_access_to_a_privileged_item_with_the_browser_extension.png)
*Request access to a privileged item with the web app*

> [!NOTE] Master password re-prompt and request access
> If a privileged item has [master password re-prompt](https://bitwarden.com/help/master-password-re-prompt/) turned on, you'll need to enter your master password before **Request access** appears.
> 
> Some access rules may also require you to request, start, or extend from an allowed network, like a company VPN.
2. Pick the window in which you'll need access to the item's credentials. Depending on the [access rule](https://bitwarden.com/help/access-rules/) for the item's shared folder, you may be asked to enter some combination of **Duration,** **Start date,** and **Start time**.
3. Depending on the access rule, you may be asked to enter a **Reason** for the access request.
4. Select **Request access**.

After your request is [granted](https://bitwarden.com/help/request-privileged-access/#2-grant-access/), which may be immediate or require an approver depending on the access rule, you can [start accessing](https://bitwarden.com/help/request-privileged-access/#3-start-access/) the item's credentials.

> [!NOTE] Access request expire after seven days
> Until you [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/), you can cancel a request from **Access requests** → **My requests**. If a request isn't approved or denied within seven days, it expires. Denied requests appear in **Access requests** → **History**.

### 2. Approve access

Every access request must be approved before you can start access. Depending on the access rule, your request is either approved automatically or [sent to an approver](https://bitwarden.com/help/grant-privileged-access/), a member with **Manage** [permission](https://bitwarden.com/help/shared-folder-permissions/) on the item's shared folder.

If your request is approved automatically, the item's status changes straight to **Ready to use**. Otherwise, it shows **Pending approval** while an approver reviews your request. If they approve it, the status changes to **Ready to use**. If they deny it, the request moves to **Access requests** → **History**.

After your request is approved, you can [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/).

> [!WARNING] Access approvers can't approve their own access.
> If you're an approver for a specific access rule, you **are not permitted to approve your own access requests**. For this reason, it may make sense for a secondary approver to be assigned **Manage** permission to your shared folders.

### 3. Start access

Once your request is approved, the [status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/) of the item will change to **Ready to use**. To begin using the item's credentials: 

### Web app

In the web app, open the item from your vault or from **Access requests** → **My requests**. Select **Start access**:

![Start access with web app](https://bitwarden.com/assets/3Jy2TCRMRu8Sro46w2wOed/12e57b89b3afd5513ed940c23ea16d42/2026-11-03_14-27-39.png)
*Start access with web app*

> [!NOTE] Network restrictions on access requests.
> Some access rules may also **require** you to request, start, or extend from an allowed network, like a company VPN.

Once access starts, the item's username, password, and any other sensitive credentials are available to view in the vault and autofill.

You can start access at any time during the window you chose in [your request](https://bitwarden.com/help/request-privileged-access/#1-request-access/). If you don't start access during that time, the approval will expire.

### Browser extension

In the browser extension, open the item and select **Start access**:

![Start access with browser extension](https://bitwarden.com/assets/lXrzmSLpeskrUiiza1L6i/b12012fc222b2e3d2b467c83d9e39421/Start_access_with_browser_extension.png)
*Start access with browser extension*

> [!NOTE] Network restrictions on access requests.
> Some access rules may also **require** you to request, start, or extend from an allowed network, like a company VPN.

Once you've started your access to the privileged item, its username, password, and any other sensitive credentials will become available for you to view and autofill.

You can start access at any time during the window you chose in [your request](https://bitwarden.com/help/request-privileged-access/#1-request-access/). If you don't start access during that time, the approval will expire.

## Manage an active access session

Once you've started access, you can use the item's credentials until your access period ends. Depending on the access rule, you can also extend your access or end it early.

### Extend access

Some [access rules](https://bitwarden.com/help/access-rules/) may allow you to file a one-time extension of access to an item's credentials, as long as you do so before the initial access window closes. 

If you're given the option, you can select the **Extend**button to extend your access period up to a duration that's pre-determined by your administrators:

![Extend or end access to a privileged item](https://bitwarden.com/assets/730RulPEPnZX8Dwi3Oplju/114090332ee7d16556d4b7beda09bef9/2026-11-03_15-43-34.png)
*Extend or end access to a privileged item*

A **Reason**is always required when you extend access, but extensions don't need approval, even if your original request did.

> [!NOTE] Network restrictions on access requests.
> Some access rules may also **require** you to request, start, or extend from an allowed network, like a company VPN.

If you're not given the option to **Extend**, you'll need to re-request access if you need more time to use the credentials.

### End access

Your access to a privileged item will end when the pre-determined access window closes. If you're done using those credentials before the window closes, open the item and select **End access** in the web app or browser extension:

![Extend or end access to a privileged item](https://bitwarden.com/assets/730RulPEPnZX8Dwi3Oplju/114090332ee7d16556d4b7beda09bef9/2026-11-03_15-43-34.png)
*Extend or end access to a privileged item*

End access when you're sure you don't need the credentials anymore. Ending access immediately cuts off your ability to use the credentials, so once you end access, you'll need to submit another request if you find you need to use the credentials again.

This is especially useful in cases where an [access rule](https://bitwarden.com/help/access-rules/) dictates that only one person can have access to an item at a time.

## Privileged item statuses

Every privileged item has a status that tells you what you can do with it next, such as request access, start access, or use its credentials. In the web app, the status appears in the **Controlled access** column. In the browser extension, you'll see it when you open the item.

| Status | Description |
|------|------|
| 🔑 **Privileged** | You are eligible to [make an access request](https://bitwarden.com/help/request-privileged-access/#1-request-access/) for this item, but don't currently have access to it. |
| 🕐 **Pending approval** | You have made an access request for this item, but it needs to be approved before you can use it. |
| ✓ **Ready to use** (When on **Access requests → Approvals** , this status is **Approved**.) | Your access request for this item has been approved, and you can [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/) when you're ready. |
| 🔓 **Access active** • x minutes left or **Ending soon** • `x minutes left` | You currently have access to this item's credentials. (In the filter list, **Active** is available, while the other statuses are listed as-is.) |
| 🔒 **Unavailable** | This item can only be accessed by one person at a time, and someone else currently has active access. |

## Access requests tracker

All users with access to privileged items will gain access to the **Access requests** tracker, which will provide several different views for monitoring and managing access requests:

![Access requests tracker](https://bitwarden.com/assets/2axRVX6EoHQkadajXFaI1P/ef9f8e0f90cb498add67de327b244789/2026-11-04_08-29-24.png)
*Access requests tracker*

- **Approvals**: If you, or a [group](https://bitwarden.com/help/about-groups/) you're in, have [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) on one of these shared folders that's subject to [access rules](https://bitwarden.com/help/access-rules/), use this view to manage requests that [you need to approve](https://bitwarden.com/help/grant-privileged-access/).
- **My requests**: When you [make access requests](https://bitwarden.com/help/request-privileged-access/#1-request-access/) for yourself, use this view to monitor their status. On this page you can see all requests that are pending and active, and for approved requests you can [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/) from here.
- **History**: Use this view for a historical record of **both** your access requests and, if applicable, your approvals. In short, **History** will contain a 90-day record of every completed exchange from your **Approvals** and **My requests** views.
