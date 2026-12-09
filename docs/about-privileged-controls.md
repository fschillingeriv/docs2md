---
URL: https://bitwarden.com/help/about-privileged-controls/
---

# About Privileged Controls

Privileged Controls protects your most sensitive shared credentials, like database passwords and admin accounts. Access rules control when and for how long members can use each credential, releasing it only after a member meets the rule's requirements and starts access. For an extra layer of security, some passwords can also be rotated automatically so they stop working once they're no longer needed. Privileged Controls has three main components:

- [Access rules](https://bitwarden.com/help/access-rules/): Apply privileged access to a [shared folder](https://bitwarden.com/help/about-shared-folders/), so members must request access to its items before they can view the credentials. You can also require approval, restrict requests to specific IP addresses, or limit access to one member at a time.
- [Password rotation](https://bitwarden.com/help/password-rotation/): Rotate a credential’s password automatically in its target system and in your vault, such as after a member’s access ends, on a set schedule, or on demand.
- [Audit log](https://bitwarden.com/help/privileged-controls-audit-log/): See when and who requested, approved, and used a credential, and when its password was rotated.

> [!NOTE] Privileged Controls and shared folder permissions
> Privileged Controls complement [shared folder permissions](https://bitwarden.com/help/shared-folder-permissions/). Shared folder permissions decide *who* can see an item, while Privileged Controls decides *when and for how long* they can access it.
> 
> Privileged Controls is also distinct from [hidden custom fields](https://bitwarden.com/help/custom-fields/), which keep values out of view but still let members autofill those values.

## Who can use Privileged Controls

Privileged Controls is available with the Enterprise plan and is billed per user. To add Privileged Controls to your organization, [contact the Bitwarden Sales team](https://bitwarden.com/contact-sales/).

Organization [owners and admins](https://bitwarden.com/help/user-types-access-control/#default-roles/) manage Privileged Controls settings: [granting members access to Privileged Controls](https://bitwarden.com/help/about-privileged-controls/#assign-members-a-privileged-controls-license/), configuring access rules, and setting up password rotation. Members with a [custom role](https://bitwarden.com/help/user-types-access-control/#custom-roles/) can also configure access rules if they have the **Manage access rules** permission, or set up password rotation if they have the **Manage rotation** permission.

Once access rules are in place, anyone with a Privileged Controls license, including owners and admins, works with them in one or both of these ways:

- **Members** with access to a privileged shared folder can see which items are in it and request access to their credentials.
- **Approvers**, members with [Manage permission](https://bitwarden.com/help/shared-folder-permissions/) on the shared folder, can approve or deny access requests.

> [!NOTE] Approving access request distinct from building access rules
> Being able to [approve an access request](https://bitwarden.com/help/grant-privileged-access/) is separate from [creating access rules](https://bitwarden.com/help/access-rules/#create-an-access-rule/). Owners, admins, and [custom role members](https://bitwarden.com/help/user-types-access-control/#custom-roles/) granted **Manage access rules** permission also need **Manage** permission on a shared folder to approve its requests. No one can approve their own request, including owners and admins.

### Assign members a Privileged Controls license

After Privileged Controls is added to your Enterprise organization, you need to grant members access to it. Follow these steps for any member that should be able to request or approve an access request:

1. Log in to the Bitwarden web app and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*
2. Select **Members**.
3. Use the ⋮ **Options icon** to select a user’s **Member role**.
4. Check **This user can access Privileged Controls**:

![Add member to Privileged Controls](https://bitwarden.com/assets/3BdZNxIz8vZe6TMfOJJRsG/a3fce494d6415b1a798a6540d85f08b3/Add_member_to_Privileged_Controls_.png)
*Add member to Privileged Controls*
5. Select **Save**.

If you need to remove a Privileged Controls license from a member, follow the previous steps and uncheck **This user can access Privileged Controls**.

## Set up access rules

> [!WARNING] Privileged credentials hidden without a license
> Once an access rule is active, members cannot fully access any items in that shared folder until they meet the rule’s requirements. If a member without a Privileged Controls license tries to open an item, they’ll see an error directing them to ask an admin for a [Privileged Controls license](https://bitwarden.com/help/about-privileged-controls/#assign-members-a-privileged-controls-license/). To avoid interruptions, make sure members of the shared folder have licenses before you create an access rule.

An access rule sets the conditions a member must meet before they can use the items in a shared folder. Depending on the rule, access can be granted automatically for a limited time, sent to an approver, or accepted only from approved IP addresses, and a custom rule can combine these settings. You can apply one access rule to multiple shared folders, so related credentials share the same requirements.

To protect a credential with an access rule and give a member limited access to it:

1. An owner, admin, or custom role member with **Manage access rules** permission [creates an access rule](https://bitwarden.com/help/access-rules/#create-an-access-rule/) and applies it to one or more shared folders. Every item in those shared folders becomes a privileged item.
2. When needed, a member [requests access to a privileged item](https://bitwarden.com/help/request-privileged-access/) from the shared folder.
3. The [request is approved](https://bitwarden.com/help/grant-privileged-access/) automatically or by an approver, depending on the access rule’s settings.
4. After approval, the member [starts access](https://bitwarden.com/help/request-privileged-access/#3-start-access/) to reveal the credential and uses it for the permitted time.
5. The member’s [access ends](https://bitwarden.com/help/request-privileged-access/#end-access/) depending on how the access rule is configured. This could be at a specific time, when the member chooses to stop their access, or when an approver revokes it.

## Set up password rotation

Password rotation changes a credential's password and saves the new password to its vault item, so the old password stops working. Rotations can run on a schedule, when a member's access ends, or on demand. With automatic rotation, the Access Connector changes the password on the system where the account lives. With [manual rotation](https://bitwarden.com/help/password-rotation/#automatic-versus-manual-rotation/), Bitwarden notifies a member when a password needs to be changed.

Owners, admins, and custom role members with the **Manage rotation** permission can set up password rotation. The details depend on your target system, but setting up automatic password rotation follows the same general process:

1. Set up the Bitwarden [Access Connector](https://bitwarden.com/help/access-connector-setup/).
2. Prepare your target system, such as registering an app in [Microsoft Entra ID](https://bitwarden.com/help/rotate-entra-id-passwords/) or writing a [custom script](https://bitwarden.com/help/rotate-passwords-with-a-custom-script/).
3. Create a [target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/) in the Admin Console.
4. [Give the Access Connector access](https://bitwarden.com/help/password-rotation/#give-access-connector-access/) to the target system.
5. [Add managed credentials](https://bitwarden.com/help/password-rotation/#add-managed-credentials/) for the accounts you want to rotate.

## How it works

> [!NOTE] WP: See encryption section
> The following information references encryption key names and processes that are discussed in [hashing, key derivation, and encryption](https://bitwarden.com/help/bitwarden-security-white-paper/#user-account-architecture/). Consider reading those details first.

Access rules and password rotation both preserve Bitwarden's zero-knowledge encryption. Bitwarden servers decide when to release encrypted credentials, but members' devices decrypt them locally, and rotation happens on your own Access Connector host.

### Access rules

Members of a shared folder already hold the **Organization Symmetric Key** needed to decrypt its items. Privileged Controls doesn't add another layer of encryption. Instead, Bitwarden servers withhold a privileged item's encrypted credential fields until the member has an active access session:

1. An organization owner or admin creates an access rule for a shared folder, making its items privileged.
2. When a member's vault syncs, Bitwarden servers send only a partial version of each privileged item, containing the encrypted name and, for login items, the encrypted website URIs. The member's client decrypts these fields locally using the item's **item key**, or the **Organization Symmetric Key** if the item doesn't have one, as it would for any shared item. The encrypted password, verification code, and other credential fields are withheld.
3. The member submits an access request. Depending on the access rule, the request is approved automatically or sent to an approver, and it may only be accepted from specific IP addresses.
4. An approver with Manage permission on the shared folder approves or denies the request.
5. When the member starts access, Bitwarden servers begin an access session and release the full encrypted item to the member's client, which decrypts it locally the same way. Without an active session, the item can't be edited.
6. When the access session expires, ends, or is revoked, Bitwarden servers withhold the credential fields again. If the managed credential is set to rotate when access ends, the Access Connector then rotates its password.

### Password rotation

Password rotation uses an Access Connector, which decrypts and updates vault items on your own host so that new passwords are never visible to Bitwarden. The Access Connector can only reach the single item it's rotating, and only while the rotation runs:

1. An organization owner or admin registers an Access Connector. Its access token consists of an **API key** for authenticating with Bitwarden servers and a unique encryption key.
2. When an owner or admin creates a target system or managed credential, their client encrypts its settings, such as the integration type, password policy, and account ID, with a content key. The content key is encrypted using the **Organization Symmetric Key**, and both are stored on Bitwarden servers.
3. The Access Connector authenticates with its**API key**, and Bitwarden servers respond with an encrypted payload containing the **Organization Symmetric Key**. The Access Connector decrypts the payload locally using its token's unique encryption key. Each access token expires after 15 minutes, so a disabled or deleted Access Connector can't keep working.
4. When a rotation is due, the Access Connector decrypts the target system and managed credential settings and verifies them. It then generates a new password from the password policy, resets the password on the target system using credentials stored only on the Access Connector's host, and confirms the new password works.
5. Once the Access Connector claims a rotation job, Bitwarden servers release the encrypted vault item for that job, and only while the job is running. The Access Connector can't fetch any other item, including items on other target systems, items that aren't due for rotation, and items that aren't privileged. It decrypts the item using its **item key**, or the **Organization Symmetric Key** if the item doesn't have one, sets the new password, and records the old one in the item's password history. It then re-encrypts the item with the same key and sends it back to Bitwarden servers, which confirm the item key hasn't changed.
