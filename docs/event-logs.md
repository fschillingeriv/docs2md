---
URL: https://bitwarden.com/help/event-logs/
---

# Event Logs

Track your organization's activity and investigate incidents with event logs, timestamped records that capture changes and usage across your Teams or Enterprise organization. You can access these logs through the [web app](https://bitwarden.com/help/event-logs/#access-event-logs/) and `/events` endpoint of the [Bitwarden Public API](https://bitwarden.com/help/event-logs/#api-responses/). While event log data is retained indefinitely, you can only view up to 367 days worth of data at a time.

## Access event logs

To review event logs in the Bitwarden web app:

1. Open the Admin Console from the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Select **Reporting** → **Event logs**.
3. (Optional) Adjust the date range and select **Update**.

Some events include a pink resource identifier in the **Event** column:

![Event identifier](https://bitwarden.com/assets/011fNmRs4fFzD5RjtL7bVT/4d99ea832798a1ae2ca8e888778da86e/Event_identifier.png)
*Event identifier*

Select the event identifier to:

- View a list of all associated events, like when an item was edited or an [Enterprise policy](https://bitwarden.com/help/policies/) was turned on.
- Go to the page where you can access and, if available, modify the resource. For example, selecting a member's identifier from**Event logs** will take you to the **Members** view and automatically filter the list down to that member.

You can also [export logs as .csv](https://bitwarden.com/help/event-logs/#export-events/) from the web app or as JSON via the [Bitwarden Public API](https://bitwarden.com/help/event-logs/#api-responses/).

## When events are saved

Bitwarden captures events at both the client and server level. While server events are recorded instantly, client events, the majority, are transmitted to the server every 60 seconds. As such, recent activity may show a brief delay. Clients automatically retry failed transmissions, but events cannot be recorded if the client loses API connectivity or is somehow modified to not send events.

> [!NOTE] Event log vulnerability
> Event logs rely on user-reported and client-level data, which technically could be modified or suppressed. Because of this potential situation, Bitwarden event logs may not suffice for security, legal forensics, or auditing purposes for all users and organizations.

## Event types

Bitwarden records over 60 event types, and each is listed below with their type codes. For each event, the event logs page displays the:

- **Timestamp** of the event
- **Client** application and IP address (hover over the **Client** column's value or the client icon for details)
- **Member** connected to the event
- **Event** description

Events are associated with a type code (`1000`, `1001`, etc...) that identifies the action captured by the event. Type codes are used by the [Bitwarden Public API](https://bitwarden.com/help/public-api/) to identify the action documented by an event.

### User events

- Logged in (`1000`)
- Changed account password. (`1001`)
- Two-step login saved (`1002`)
- Two-step login turned off (`1003`)
- [Recovered account](https://bitwarden.com/help/two-step-recovery-code/) from two-step login. (`1004`)
- Login attempted failed with incorrect password. (`1005`)
- Login attempt failed with incorrect two-step login. (`1006`)
- User exported their individual vault items. (`1007`)
- User reset their master password through [account recovery.](https://bitwarden.com/help/account-recovery/) (`1008`)
- User migrated their decryption key with [Key Connector.](https://bitwarden.com/help/about-key-connector/) (`1009`)
- User requested [device approval.](https://bitwarden.com/help/approve-a-trusted-device/) (`1010`)
- User set a master password during TDE offboarding. (`1011`).

### Item events

- Created item `item-identifier`. (`1100`)
- Edited item `item-identifier`. (`1101`)
- Permanently Deleted item `item-identifier`. (`1102`)
- Created attachment for item `item-identifier`. (`1103`)
- Deleted attachment for item `item-identifier`. (`1104`)
- Moved item `item-identifier` to an organization. (`1105`)
- Edited shared folder for item `item-identifier`. (`1106`)
- Viewed item `item-identifier`. (`1107`)
- Viewed password for item `item-identifier`. (`1108`)
- Viewed hidden field for item `item-identifier`. (`1109`)
- Viewed security code for item `item-identifier`. (`1110`)
- Copied password for item `item-identifier`. (`1111`)
- Copied hidden field for item `item-identifier`. (`1112`)
- Copied security code for item `item-identifier`. (`1113`)
- Auto-filled item `item-identifier`. (`1114`)
- Sent item `item-identifier` to trash. (`1115`)
- Restored item `item-identifier`. (`1116`)
- Viewed Card Number for item `item-identifier`. (`1117`)
- Viewed security code for item `item-identifier`. (`1118`)

### Shared folder events

- Created shared folder `folder-identifier`. (`1300`)
- Edited shared folder `folder-identifier`. (`1301`)
- Deleted shared folder `folder-identifier`. (`1302`)

### Group events

- Created group `group-identifier`. (`1400`)
- Edited group `group-identifier`. (`1401`)
- Deleted group `group-identifier`. (`1402`)

### Organization events

- Invited user `user-identifier`. (`1500`)
- Confirmed user `user-identifier`. (`1501`)
- Edited user `user-identifier`. (`1502`)
- Removed user `user-identifier`. (`1503`)
- Edited groups for user `user-identifier`. (`1504`)
- Unlinked SSO for user `user-identifier`. (`1505`)
- User `user-identifier` enrolled in account recovery. (`1506`)
- User `user-identifier` withdrew from account recovery. (`1507`)
- [Account recovery](https://bitwarden.com/help/account-recovery/) with master password initiated for `user-identifier`. (`1508`)
- Reset SSO link for user `user-identifier`. (`1509`)
- `user-identifier` logged in using SSO for the first time. (`1510`)
- Revoked organization access for `user-identifier`.* *(`1511`)
- Restored organization access for `user-identifier`.* *(`1512`)
- Approved device for `user-identifier`. (`1513`)
- Denied device for `user-identifier`. (`1514`)
- Deleted user `user-identifier`. (`1515`)
- User `user-identifier` left organization. (`1516`)
- Automatically confirmed user `user-identifier`. (`1517`)
- User `user-identifier` self-revoked from organization. (`1518`)
- [Account recovery](https://bitwarden.com/help/account-recovery/) with two-step login initiated for user-identifier. (`1519`)
- Clicked vault banner button (`1522`)
- Staged user `user-identifier` added (`1523`)
- Member `user-identifier` accepted invitation through invite link. (`1524`)
- Updated `user-identifier` [email address](https://bitwarden.com/help/change-members-account-email-and-name/). (`1525`)
- Edited organization settings. (`1600`)
- Purged organization vault. (`1601`)
- Exported organization vault. (`1602`)
- Organization Vault accessed by a managing [Provider.](https://bitwarden.com/help/providers/) (`1603`)
- Organization enabled SSO. (`1604`)
- Organization disabled SSO. (`1605`)
- Organization enabled Key Connector. (`1606`)
- Organization disabled Key Connector. (`1607`)
- Families Sponsorships synced. (`1608`)
- Modified shared folder management setting. (`1609`)
- Turned on [Restrict shared folder creation](https://bitwarden.com/help/collection-management/#restrict-collection-creation-to-owners-and-admins/) setting. (`1610`)
- Turned off [Restrict shared folder creation](https://bitwarden.com/help/collection-management/#restrict-collection-creation-to-owners-and-admins/) setting. (`1611`)
- Turned on [Restrict shared folder deletion](https://bitwarden.com/help/collection-management/#restrict-collection-deletion-to-owners-and-admins/) setting. (`1612`)
- Turned off [Restrict shared folder deletion](https://bitwarden.com/help/collection-management/#restrict-collection-deletion-to-owners-and-admins/) setting. (`1613`)
- Turned on [Restrict item deletion](https://bitwarden.com/help/collection-management/#restrict-item-deletion-to-members-with-the-manage-collection-permissions/) setting. (`1614`)
- Turned off [Restrict item deletion](https://bitwarden.com/help/collection-management/#restrict-item-deletion-to-members-with-the-manage-collection-permissions/) setting. (`1615`)
- Turned on [Allow owners and admins to manage all shared folders and items](https://bitwarden.com/help/collection-management/#allow-owners-and-admins-to-manage-all-collections-and-items-from-the-admin-console/) setting. (`1616`)
- Turned off [Allow owners and admins to manage all shared folders and items](https://bitwarden.com/help/collection-management/#allow-owners-and-admins-to-manage-all-collections-and-items-from-the-admin-console/) setting. (`1617`)
- Accepted transfer to organization ownership. (`1618`)
- Revoked for declining transfer to organization ownership. (`1619`) This event has been depreicated. Users will now see (`1518`)
- Turned on Automatic user confirmation setting. (`1620`)
- Turned off Automatic user confirmation setting. (`1621`)
- Added Automatic user confirmation policy. (`1622`)
- Removed Automatic user confirmation policy. (`1623`)
- Created invite link. (`1624`)
- Edited allowed domains for invite link. (`1625`)
- Deleted invite link. (`1626`)
- Copied invite link. (`1627`)
- Regenerated invite link. (`1628`)
- Modified policy `policy-identifier`. (`1700`)
- Added domain `domain-name`. (`2000`)
- Removed domain `domain-name`. (`2001`)
- `domain-name` verified. (`2002`)
- `domain-name `not verified. (`2003`)

### Secrets Manager events

Secrets Manager events are available both from the **Reporting** tab of your organization vault and from the [machine account Event logs page](https://bitwarden.com/help/service-accounts/#service-account-events/). Secrets Manager events can be reviewed by Admins, Owners, and individuals with the appropriate custom role to view, regardless of individual access to Secrets Manager. The following Secrets Manager events are captured:

- Accessed a secret with identifier: `secret-identifier`. (`2100`)
- Created a new secret with identifier: `secret-identifier` (`2101`)
- Edited a secret with with identifier: `secret-identifier`* *(`2102`)
- Deleted a secret with identifier: `secret-identifier`* *(`2103`)
- Permanently deleted a secret with identifier: `secret-identifier`* *(`2104`)
- Accessed a project with identifier: `project-identifier`.* *(`2200`)
- Created a new project with identifier: `project-identifier`* *(`2201`)
- Edited a project with identifier: `project-identifier` (`2202`)
- Deleted a project with identifier: `project-identifier`* *(`2203`)
- Added user: `user-identifier` to machine account with identifier: `machine-account-identifier` (`2300`)
- Removed user: `user-identifier` from machine account with identifier: `machine-account-identifier` (`2301`)
- Added group: `group-identifier` to machine account with identifier: `machine-account-identifier` (`2302`)
- Removed group: `group-identifier` from machine account with identifier: `machine-account-identifier`* *(`2303`)
- Created machine account with identifier: `machine-account-identifier` (`2304`)
- Deleted machine account with identifier: `machine-account-identifier `(`2305`)

### Send events

- Created text Send `send-id` (`2500`)
- Created text Send `send-id` with email verification (`2501`)
- Created text Send `send-id` with password (`2502`)
- Created file Send `send-id` (`2503`)
- Created file Send `send-id` with email verification (`2504`)
- Created file Send `send-id` with password (`2505`)
- Edited text Send `send-id` (`2506`)
- Edited file Send `send-id` (`2507`)
- Deleted text Send `send-id` (`2508`)
- Deleted file Send `send-id` (`2509`)
- Accessed text Send `send-id` created by `user-id` (`2510`)
- Accessed file Send `send-id` created by `user-id` (`2511`)
- Send `send-id` disabled by policy (`2512`)
- Send `send-id` enabled by policy (`2513`)

> [!NOTE] Manage Send policy event log
> Organization members can create a [Bitwarden Send](https://bitwarden.com/help/about-send/) unless the [Manage Send and share](https://bitwarden.com/help/policies/#manage-send-and-share/) policy restricts it. When the policy is turned on, any existing Sends that don’t meet its settings is deactivated, and event `2512` is logged for each one. If the policy is later turned off, those Sends are reactivated, and event `2513` is logged for each one.
- Created item Send `send-id (2514)`
- Edited item Send `send-id (2515)`
- Deleted item Send `send-id (2516)`
- Accessed item Send `send-id` created by `user-id (2517)`

### Privileged Controls events

If your organization uses [Privileged Controls](https://bitwarden.com/help/about-privileged-controls/), event logs record access requests, access sessions, access rule changes, and password rotations, so you can keep a long-term record or [send it to a SIEM](https://bitwarden.com/help/event-logs/#siem-and-external-systems-integrations/). For the full record, including which access rule changed and any target system, Access Connector, or managed credential changes, use the [Privileged Controls audit log](https://bitwarden.com/help/privileged-controls-audit-log/).

> [!NOTE] request v. access identifiers in event logs
> A `request-identifier` represents a member’s [request for access](https://bitwarden.com/help/request-privileged-access/#1-request-access/) to a privileged item. An `access-identifier` represents a single [access session](https://bitwarden.com/help/request-privileged-access/#manage-an-active-access-session/), from when the member starts access until it ends or is revoked.

The following Privileged Controls events are captured:

- Requested privileged access to item `item-identifier` (request `request-identifier`). (`2600`)
- Approved privileged access to item `item-identifier` (request `request-identifier`). (`2601`)
- Denied privileged access to item `item-identifier` (request `request-identifier`). (`2602`)
- Activated privileged access to item `item-identifier` (access `access-identifier`). (`2603`)
- Revoked privileged access to item `item-identifier` (access `access-identifier`). (`2604`)
- Cancelled the privileged access request for item `item-identifier` (access `access-identifier`). (`2605`)
- Extended privileged access to item `item-identifier` (access `access-identifier`). (`2606`)
- Privileged access to item `item-identifier` expired (access `access-identifier`). (`2607`)
- Could not activate privileged access to item `item-identifier` (request `request-identifier`). (`2608`)
- Created a privileged access rule. (`2609`)
- Edited a privileged access rule. (`2610`)
- Deleted a privileged access rule. (`2611`)
- Rotated the credential for item `item-identifier` (`2612`)
- Could not rotate the credential for item `item-identifier` (`2613`)

### Provider events

When any of the above events is executed by a member of an [administering provider](https://bitwarden.com/help/providers/), the **User** column will record the name of the provider. Additionally, a provider-specific event will record whenever a member of an administering provider accesses your organization vault:

![Provider accessing events](https://bitwarden.com/assets/4e95ZWDt6ZBPfina42MZhP/d4653c6aebb2bcff6186e6d49415da61/2024-12-05_09-47-18.png)
*Provider accessing events*

## Export events

To export a `.csv` of all events within the specified date range, select **Export**:

![Export Event Logs ](https://bitwarden.com/assets/QL3nTOsAOsCPQtQTONOEw/fe1ad198b4fda82f19d8ffac11dd4898/Export_event_logs.png)
*Export Event Logs *

For example:

```
message,appIcon,appName,userId,userName,userEmail,date,ip,type
Logged in.,fa-globe,Web Vault - Chrome,1234abcd-56de-78ef-91gh-abcdef123456,Alice,alice@bitwarden.com,2021-06-14T14:22:23.331751Z,111.11.111.111,User_LoggedIn
Invited user zyxw9876.,fa-globe,Unknown,1234abcd-56de-78ef-91gh-abcdef123456,Alice,alice@bitwarden.com,2021-06-14T14:14:44.7566667Z,111.11.111.111,OrganizationUser_Invited
Edited organization settings.,fa-globe,Web Vault - Chrome,9876dcba-65ed-87fe-19hg-654321fedcba,Bob,bob@bitwarden.com,2021-06-07T17:57:08.1866667Z,222.22.222.222,Organization_Updated
```

> [!TIP] Member list export
> You can also download a .`.csv` [list of members](https://bitwarden.com/help/managing-users/#download-list-of-members/) that includes account-specific details, like whether Secrets Manager is activated and their status in the organization.

## API responses

Access event logs from the `/events` endpoint of the [Bitwarden Public API](https://bitwarden.com/help/public-api/) to return a JSON response, such as:

```
{
 "object": "list",
 "data": [
 {
 "object": "event",
 "type": 1000,
 "itemId": "string",
 "collectionId": "string",
 "groupId": "string",
 "policyId": "string",
 "memberId": "string",
 "actingUserId": "string",
 "date": "2020-11-04T15:01:21.698Z",
 "device": 0,
 "ipAddress": "xxx.xx.xxx.x"
 }
 ],
 "continuationToken": "string"
}
```

## SIEM and external systems integrations

Bitwarden provides a comprehensive set of integrations with Security Information and Event Management (SIEM) platforms that leverage event logs:

- [Elastic SIEM](https://bitwarden.com/help/elastic-siem/)
- [Microsoft Sentinel SIEM](https://bitwarden.com/help/microsoft-sentinel-siem/)
- [Panther SIEM](https://bitwarden.com/help/panther-siem/)
- [Rapid7 SIEM](https://bitwarden.com/help/rapid7-siem/)
- [Sumo Logic SIEM](https://bitwarden.com/help/sumo-logic-siem/)
- [Splunk SIEM](https://bitwarden.com/help/splunk-siem/)

Bitwarden also provides multiple methods for accessing data that may be relevant to SIEM platforms for which there is not currently a specific integration. For help configuring a SIEM that isn't listed above, refer to [Non-native SIEM](https://bitwarden.com/help/non-native-siem/) or [generic HEC integration](https://bitwarden.com/help/http-event-collector/).
