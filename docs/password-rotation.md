---
URL: https://bitwarden.com/help/password-rotation/
---

# Password Rotation

[Privileged Controls](https://bitwarden.com/help/about-privileged-controls/) can rotate credential passwords in your organization's vault, either automatically or by tracking when members need to change them manually. You set up rotation from the Admin Console, where you can also manage rotated credentials over time.

To set up and manage rotation, you must be an organization owner, admin, or have a [custom role](https://bitwarden.com/help/user-types-access-control/#custom-roles/) with **Manage rotation** permission.

## Automatic versus manual rotation

Privileged Controls can rotate passwords automatically or manually. You choose a **Rotation method** when [creating a target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/), which represents the external service where the accounts live. The rotation method determines how passwords are changed for every managed credential on that target system:

- **Automatic**: The [Access Connector](https://bitwarden.com/help/access-connector-setup/) changes the password on the target system and updates the vault item with a new password that meets the target system's password policy. Rotation happens on the managed credential's schedule, on demand, or when someone's access ends.
- **Manual**: Bitwarden tracks when each password is due but doesn't change it, so the Access Connector is not needed. When a credential is due, its status changes to **Rotation due**. A member then changes the password on the target system, [updates the vault item](https://bitwarden.com/help/managing-items/#edit/), and selects **Mark as rotated**. The password policy is guidance only, since Bitwarden doesn't generate or check the new password.

> [!WARNING] Can't change target system type, automatic or manual
> You can't change a target system's rotation method, **Automatic** or **Manual,** after you create it. To use a different rotation method, [create a new target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/).

## Set up password rotation

Password rotation links the target systems that host your accounts, such as a [Microsoft Entra ID](https://bitwarden.com/help/rotate-entra-id-passwords/) tenant or [Active Directory](https://bitwarden.com/help/rotate-active-directory-passwords/) domain, to managed credentials in your vault. Automatic rotation also uses the Access Connector to change passwords for you.

To set up **automatic rotation**, complete every step in this section. For **manual rotation**, you only need to [create a target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/) and [add managed credentials](https://bitwarden.com/help/password-rotation/#add-managed-credentials/).

### Set up the Bitwarden Access Connector

**Automatic rotation** requires the Access Connector, a service you run in your own environment that changes passwords on your target systems and updates the matching vault items. [Set up the Access Connector](https://bitwarden.com/help/access-connector-setup/) before you create a target system, so it's available to select for automatic rotation.

**Manual rotation** works without the Access Connector, so begin by [creating a target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/).

### Create a target system

Target systems represent an external service, like a Microsoft Entra ID tenant, where credentials need to be rotated. Target systems can enforce automatic or manual rotation, as well as password requirements like length and allowed characters. To create a target system:

1. In the Admin Console, go to **Privileged Controls** → **Rotation**.
2. Select + **Add**.
3. Select **Target system**.
4. On the **Add target system** page:

 - Enter a descriptive **Name**.
 - Choose a [Rotation method](https://bitwarden.com/help/password-rotation/#automatic-versus-manual-rotation/):

 - **Automatic**: The Access Connector rotates passwords for you. If selected, choose a **Type**, [Entra](https://bitwarden.com/help/rotate-entra-id-passwords/), [Active directory](https://bitwarden.com/help/rotate-active-directory-passwords/), or [**Custom script**](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/). Select the **Access connector** that will rotate it.
 - **Manual**: Notify a member with access that the credential needs to be rotated.
 - Set a **Password policy** for this target system to dictate the requirements for passwords that will be created on rotation.
5. Select **Save**.

> [!TIP] Privileged Controls - Assign Access Connector
> You can later [edit some target system settings](https://bitwarden.com/help/password-rotation/#manage-target-system-settings/), like assigning Access Connectors, using the ⋮ **Options menu**:
> 
> 
> ![Edit target system](https://bitwarden.com/assets/3PE8zyTLIAdhyqFbOeVBfz/f11c2d953adeb54a1540289673b53bd3/Edit_target_system.png)
> *Edit target system*

### Give Access Connector access

**Manual rotation** does not use the Access Connector, so skip to [adding managed credentials](https://bitwarden.com/help/password-rotation/#add-managed-credentials/).

When setting up **automatic rotation**, the Access Connector needs credentials for each target system it rotates passwords on. These belong to an identity that's allowed to reset passwords on that system, such as an Entra ID app registration or an admin API token. They never include the password of the account being rotated, and they're never sent to Bitwarden.

[Add each credential to the Access Connector's environment](https://bitwarden.com/help/access-connector-setup/#add-target-system-credentials/), in the same place as its token, as a variable named after the target system's ID. To build the name, start with `BWAC_`, add the target system's ID in uppercase with hyphens replaced by underscores, then add the setting name. For example:

```plain text
BWAC_85808642_BABA_4B8E_8C34_B48000D60A0A_CLIENT_SECRET=…
```

The settings you need depend on the integration type:

| Integration type | Settings |
|------|------|
| Active Directory | `LDAP_HOST`, `BIND_DN`, `BASE_DN`, `BIND_PASSWORD`, and `CA_CERTIFICATE`. [Learn more](https://bitwarden.com/help/rotate-active-directory-passwords/). |
| Microsoft Entra ID | `TENANT_ID`, `CLIENT_ID`, and `CLIENT_SECRET` from your app registration. |
| Custom script | `SCRIPT`, the path to your script, plus any settings your script needs, such as an API token. |

Restart the Access Connector after adding credentials. If a required setting is missing, the rotation fails and the error names the variable to add.

> [!TIP] Non-secret settings can go in the configuration file
> Settings that aren't secret, such as a script path or tenant ID, can go in the [Access Connector's configuration file](https://bitwarden.com/help/access-connector-setup/#configuration-file/) instead.

### Add managed credentials

Next, assign credentials in your vault to the target system:

1. In the Admin Console, select **Privileged Controls** → **Rotation**.
2. Select + **Add**.
3. Select **Managed credential**.
4. On the **Add managed credential** page:

 - Choose the **Credential name**, vault item, to rotate. It must be a login item. Items that are already in rotation aren't listed.
 - Choose the **Target system** that hosts the account.

> [!WARNING] Can't change target system on a managed credential
> You can't change a managed credential's target system after you save it. If the target system you need doesn't exist yet, select **Add target system** below the dropdown menu. After you save the new target system, you'll return to this page with it preselected.
 - In **Account identity**, enter the account's username on the target system, for example `name@company.com`. For Microsoft Entra ID, you can also use the user's object ID.
 - Check **Terminate active sessions after rotation** to sign out anyone still using the old password after each rotation. This option is available only after you select a target system that supports it. If Bitwarden can't end active sessions, the password is still rotated, but people who are already signed in may stay signed in.
 - From **Schedule**, choose how often to rotate the password. All schedules run in UTC. You can choose:

 - **None**: Rotate only on demand or, if turned on, when someone's access ends.
 - Preset times:**Hourly**, **Every 6 hours**, **Daily**, **Weekly**, or**Monthly**
 - **Interval**: Rotate every set number of **Days** or **Months** at the **Time of day (UTC)** you choose.
 - **Custom**: Enter a Quartz cron expression for schedules the other options can't create.
 - Check **Rotate when access ends** to trigger an automatic password rotation job after someone's [access ends](https://bitwarden.com/help/request-privileged-access/#end-access/), so the password they used stops working. For [manual rotation](https://bitwarden.com/help/password-rotation/#automatic-versus-manual-rotation/), the credential is marked **Rotation due** instead.
5. Select **Save**.

> [!NOTE] Rotation can break services that use the password
> Rotating a password can break services that depend on it. Bitwarden doesn't update anything other than the vault item, so schedule rotations for service accounts during a maintenance window, and test with a non-production account first.

## Test rotation

Before relying on a schedule, run a rotation by hand to confirm everything is connected:

1. On the **Managed credentials** tab, open the options menu for the credential and select **Rotate now**.
2. When the rotation finishes, select the credential ⋮ → [eye]**View rotation history**to check its results.

If the rotation fails, the [rotation history](https://bitwarden.com/help/password-rotation/#review-rotation-history/) will explain what to fix, for example a missing target system credential.

## Manage target system settings

From the ⋯ **Options menu** on the **Target systems** tab, you can:

- **Edit target system**: Change some target system settings, such as the name or password policy. You can't change a target system's rotation method or type.
- **Copy system ID**: Copy the target system's ID, used to [set up target system settings in the Access Connector](https://bitwarden.com/help/access-connector-setup/#add-target-system-credentials/).
- **Assign access connectors**: For automatic target systems only. Choose an active Access Connector that isn't already assigned to rotate passwords on this target system. [Assigning additional Access Connectors](https://bitwarden.com/help/access-connector-setup/#run-more-than-one-access-connector/) lets you rotate more passwords at once or keep rotating if a host goes down.
- **Deactivate**: Stop rotations on the target system without deleting it. Pending rotations wait until you select **Activate**.
- **Delete target system**: Permanently remove the target system and its Access Connector assignments. Before you can delete it, remove its managed credentials from rotation. To stop rotations without deleting the target system, select **Deactivate** instead.

## Manage credential rotation settings

From the ⋯ **Options menu** on the **Managed credentials** tab, you can:

- **Edit credential**: Change rotation settings, such as the target system or schedule. To [see past rotation](https://bitwarden.com/help/password-rotation/#review-rotation-history/) attempts and their outcomes, select the **History** tab.
- **Rotate now**: Change the password immediately. This option is unavailable if a rotation is already in progress, rotation for the credential is paused, or its target system is inactive. You also can't rotate a password on demand within one minute of its last rotation.
- **Mark as rotated**: For [manually rotated](https://bitwarden.com/help/password-rotation/#automatic-versus-manual-rotation/) credentials only. Record a password change you made outside Bitwarden, then [update the item](https://bitwarden.com/help/managing-items/#edit/) with the new password from your vault.
- **Pause rotation**: Temporarily stop scheduled rotation without losing its settings. A rotation already in progress will finish.
- **Resume rotation**: Restart scheduled rotation for a paused credential. A manually rotated credential that's past its due date is marked **Rotation due** as soon as you resume it.
- **Remove from rotation**: Stop managing rotation for the credential. After you confirm, Bitwarden deletes its rotation settings and removes it from the **Managed credentials** list. The item stays in your vault with its last saved password.

## Review rotation history

Managed credentials include a history of rotations, results, and rotation failures. To access the credential history, navigate to the **Managed credentials** tab, and select a credential's ⋮ options → [eye]**View rotation history** to view a credential's rotations. The history page shows what started each rotation:

| **Trigger** | **Description** |
|------|------|
| Scheduled | The credential was rotated automatically on its rotation schedule. |
| On demand | A member selected **Rotate now**. |
| Access ended | The credential was rotated automatically after a member's privileged access ended. |

> [!NOTE] Manual rotations arent shown in rotation history
> Manual rotations are not currently shown in rotation history.

Rotation events also appear in **Privileged Controls** → [**Audit log**](https://bitwarden.com/help/privileged-controls-audit-log/) and the organization's [event logs](https://bitwarden.com/help/event-logs/). To review an item's previous passwords, updated with Privileged Controls or by [editing an item](https://bitwarden.com/help/managing-items/#edit/), open the item's [password history](https://bitwarden.com/help/password-and-generator-history/#password-history/).
