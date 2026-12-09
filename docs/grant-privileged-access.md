---
URL: https://bitwarden.com/help/grant-privileged-access/
---

# Grant Privileged Access

When your organization uses [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/), members must [request access](https://bitwarden.com/help/request-privileged-access/#1-request-access/) to any item in a shared folder that has an access rule. These [items still appear in their vaults](https://bitwarden.com/help/access-rules/#what-members-see/), but credentials like usernames and passwords are **released only after an approved request is started**.

## Manage pending access requests

If you, or a [group](https://bitwarden.com/help/about-groups/) you're in, have [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) on one of these shared folders, you're an approver for its access requests. You can review and manage them from the **Access requests** tracker:

![Manage access requests](https://bitwarden.com/assets/3dHVqTHrMf5ke1uKFfzvbH/8a2104acf4c4fa2118abbc61a78d8b1f/Access_approvals_dashboard_.png)
*Manage access requests*

From the **Approvals** tab, you can:

- **Approve** an access request: Approving a request allows a user to [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/). Credentials become available to the user when they start access, not when their request is approved. You can optionally leave a comment to be recorded in the [audit logs](https://bitwarden.com/help/privileged-controls-audit-log/).
- **Deny** an access request: When you deny a request, you'll be **required** to cite a reason for denial to be recorded in the [audit logs](https://bitwarden.com/help/privileged-controls-audit-log/).
- **Monitor active access**: Keep track of all active access for your managed shared folders. Active access starts when the user [starts access](https://bitwarden.com/help/request-privileged-access/#3-start-access/), not when their request is approved.
- **Revoke**active access: Revoking active access will end that user's ability to use the item's credentials immediately.

> [!NOTE] Access request expire after seven days
> Until you [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/), you can cancel a request from **Access requests** → **My requests**. If a request isn't approved or denied within seven days, it expires. Denied requests appear in **Access requests** → **History**.

## Track your access requests and history

The **Access requests** view also includes the following tabs:

- **My requests**: When you [make access requests](https://bitwarden.com/help/request-privileged-access/#1-request-access/) for yourself, use this view to monitor their [status](https://bitwarden.com/help/request-privileged-access/#privileged-item-statuses/). On this page you can see all requests that are pending and active, and for approved requests you can [start access](https://bitwarden.com/help/request-privileged-access/#3-start-access/) from here.

> [!WARNING] Access approvers can't approve their own access.
> If you're an approver for a specific access rule, you **are not permitted to approve your own access requests**. For this reason, it may make sense for a secondary approver to be assigned **Manage** permission to your shared folders.
- **History**: Use this view for a historical record of both your access requests and, if applicable, your approvals. **History** will contain a 90-day record of every completed exchange from your **Approvals** and **My requests** views.
