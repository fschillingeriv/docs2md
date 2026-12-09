---
URL: https://bitwarden.com/help/privileged-controls-audit-log/
---

# Privileged Controls Audit Log

The [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/) audit log records access requests, approval decisions, periods of access, access rule changes, and password rotation activity across your organization. Organization vault owners, admins, and custom role members with **Access event logs** permission can use it to see who requested, approved, and used a privileged credential. The audit log can also be filtered and exported to share it with others, such as during a security review or compliance audit.

> [!NOTE] Event logs different from audit logs
> The [audit log](https://bitwarden.com/help/privileged-controls-audit-log/) is a filtered tracking interface specifically for Privileged Controls activity. Activity across your organization, such as Password Manager, Secrets Manager, and Privileged Controls are located in [event logs](https://bitwarden.com/help/event-logs/).

## Access audit logs

Privileged Controls activity appears in several locations in the web vault:

| Location | What it shows |
|------|------|
| In the **Admin Console**, navigate to **Privileged Controls → Audit log**. | All [Privileged Controls events](https://bitwarden.com/help/privileged-controls-audit-log/#log-events/) in your organization |
| In the **Password Manager**, navigate to **Access requests → History**. | A 90-day record of your completed access requests and, if you're an approver, completed requests for shared folders where you have [Manage permission](https://bitwarden.com/help/shared-folder-permissions/), including the reason given for each request |
| In the **Admin Console**, go to **Privileged Controls → Rotation →** **Managed credentials**. Open a managed credential and select **History**. | [Password rotation](https://bitwarden.com/help/access-connector-setup/) jobs for that credential, including the result, duration, and number of attempts |
| In the **Admin Console**, navigate to **Reporting → Event logs**. | Some [Privileged Controls events](https://bitwarden.com/help/privileged-controls-audit-log/#log-events/) in your organization are located in the **Event logs**. |

### View audit log

To view the audit log, open the Admin Console and select **Privileged Controls → Audit log**. Each row is one event and contains:

| Column | Description |
|------|------|
| **Timestamp** | When the event happened |
| **Event** | The [type of event](https://bitwarden.com/help/privileged-controls-audit-log/#log-events/), such as **Request approved** or **Access activated**. |
| **Actor** | The member who performed the action, or **System** when Bitwarden performed it automatically, such as offering a credential to an access connector for rotation |
| **Requester** | The member who requested access |
| **Item** | The privileged item the event relates to |
| **Duration** | The length of access requested or granted, where it applies |

### Filter

Use the filters at the top of the audit log to narrow the results:

| Filter | Use it to find |
|------|------|
| **Event** | Events of one type, for example, every denied request |
| **Actor** | Every action a specific person performed |
| **Requester** | Every request a specific member made |
| **Item** | Every event related to a specific credential or access rule |
| **Time period** | Events from **Today**, the **Past 7 days**, the **Past 30 days**, **All time**, or a **Custom** date range |

To download the filtered results, select **Export**⬇️ . The export includes only the events that match your current filters.

## Example

See who accessed a specific credential, when, and why:

1. In the audit log, select the **Item** filter and choose the credential.
2. Select the **Time period** filter and choose the range you want to review, for example, **Past 30 days**.
3. Review the results. Each request shows the requester, the approver, the approved duration, and when access started and ended.
4. Select **Export**⬇️ to download the results.

## Log events

The audit log records the following events:

### Requests 

| Event | Recorded when |
|------|------|
| **Access requested** | A member submits a request for access. |
| **Request approved** | A request is manually or automatically approved. |
| **Request denied** | An approver denies a request. Denials always include a reason. |
| **Request canceled** | A member cancels their request. |

### Access

| Event | Recorded when |
|------|------|
| **Access activated** | A member starts approved access. |
| **Access extended** | A member extends active access. |
| **Access expired** | Access ends at its scheduled end time. |
| **Access ended by requestor** | The member with access ends their own access before its scheduled end time. (The **Access revoked** filter displays two event types: **Access ended by requestor** and**Access revoked**.) |
| **Access revoked** | An approver ends another member's access before its scheduled end time. (The **Access revoked** filter displays two event types: **Access ended by requestor** and **Access revoked**.) |
| **Activation rejected** | A member tries to start access but can't, for example because another member has active access to a single-user item. |
| **Controlled access bypassed** | A privileged item is added to a [shared folder without an active access rule](https://bitwarden.com/help/access-rules/#items-in-multiple-shared-folders/), so members of that shared folder can view its credentials without requesting access. One event is recorded for each affected item. |
| **Vault exported** | A member [exports the shared vault](https://bitwarden.com/help/export-shared-vaults/) and the export includes at least one privileged item. |

### Rules

| Event | Recorded when |
|------|------|
| **Access rule created** | An owner, admin, or custom role member with **Manage access rules** permission creates an access rule. |
| **Access rule updated** | An owner, admin, or custom role member with **Manage access rules** permission edits, activates, or deactivates an access rule. |
| **Access rule deleted** | An owner, admin, or custom role member with **Manage access rules** permission deletes an access rule. |

### Password rotation

> [!NOTE] Credential rotation History tab
> For details on a specific credential's rotation jobs, see its [**History tab**](https://bitwarden.com/help/password-rotation/#review-rotation-history/). To see an item's previous passwords, changed via password rotation or manually, review the item's [password history](https://bitwarden.com/help/password-and-generator-history/#password-history/).

| Event | Recorded when |
|------|------|
| **Rotation offered to access connector** | A rotation job is created and offered to an access connector. |
| **Rotation dispatched** | An access connector takes a rotation job and begins working on it. |
| **Rotation released** | Bitwarden releases a rotation job from an offline access connector so the job can be offered again. |
| **Credential rotated** | An access connector rotates a credential's password successfully. |
| **Rotation attempt failed** | A rotation attempt fails, and the job is retried until it succeeds, reaches the maximum number of attempts, or times out. |
| **Rotation failed** | A rotation job fails. |
| **Rotation timed out** | A rotation job doesn't finish in time. |
| **Rotation report rejected** | Bitwarden rejects an access connector's report of a rotation result, for example because it timed out or was released to another Access Connector. |
| **Vault write rejected** | Bitwarden rejects an access connector's update to a vault item after a rotation. |
| **Manual rotation due** | A credential on a manual target system is due to be rotated. |
| **Manual rotation recorded** | A member marks a credential as rotated after changing its password outside Bitwarden. |

### Managed credentials

| Event | Recorded when |
|------|------|
| **Rotation config created** | A managed credential is added. |
| **Rotation config updated** | A managed credential's rotation settings are edited. |
| **Rotation config deleted** | A credential is removed from rotation. |
| **Rotation paused** | Scheduled rotation is paused for a managed credential. |
| **Rotation resumed** | Scheduled rotation is resumed for a managed credential. |

### Target systems

| Event | Recorded when |
|------|------|
| **Target system registered** | A target system is created. |
| **Target system updated** | A target system is edited. |
| **Target system activated** | A target system is activated. |
| **Target system deactivated** | A target system is deactivated. |
| **Target system deleted** | A target system is deleted. |

### Access Connectors

| Event | Recorded when |
|------|------|
| **Access connector registered** | An access connector is registered with the organization. |
| **Access connector activated** | An access connector is activated. |
| **Access connector deactivated** | An access connector is deactivated. |
| **Access connector deleted** | An access connector is deleted. |
| **Access connector assigned to target** | An access connector is assigned to a target system. |
| **Access connector unassigned from target** | An access connector is removed from a target system. |
