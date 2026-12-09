---
URL: https://bitwarden.com/help/rotate-active-directory-passwords/
---

# Rotate Active Directory Passwords

[Privileged Controls](https://bitwarden.com/help/about-privileged-controls/) can rotate the passwords of accounts in an on-premises Active Directory domain. The Access Connector resets each password on a domain controller over LDAPS, confirms the change by signing in as the account with the new password, and saves the new password to the vault item. The account isn't required to change its password at next sign-in.

## Requirements

You'll need:

- A running [Access Connector](https://bitwarden.com/help/access-connector-setup/) on a host that can reach a domain controller on TCP port `636` (LDAPS).
- A domain controller with an LDAPS certificate that lists the domain controller's host name, for example `dc1.corp.example.com`.
- Permission to create a user account and delegate control on the organizational unit (OU) that holds the accounts you want to rotate.
- A **Login** item in the organization vault for each account you want to rotate.
- A domain controller running Windows Server 2022 or Windows Server 2025.

## Prepare the domain controller

The Access Connector only connects over LDAPS. In order to make a secure connection from the Access Connector to the domain controller, you may need to make changes to your Active Directory configuration. Refer to Microsoft's documentation to [enable LDAP over SSL with a third-party certification authority](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/enable-ldap-over-ssl-3rd-certification-authority).

We also recommend that you:

- Allow only the Access Connector host to reach port `636` on the domain controller.
- Turn on **Audit User Account Management**, so Windows records each password reset as event `4724`.

### Get the certificate authority's certificate

The Access Connector must trust the certificate on your domain controller. If the Access Connector host already trusts the certificate authority that issued it, for example your company's certificate authority, skip this section.

Otherwise, ask your Active Directory administrator for your root certificate authority's certificate, and the issuing certificate authority's certificate if it's different. Save them together in one PEM file on the Access Connector host where the Access Connector can read it:

- **Linux and macOS**: `/etc/bwac/ad-ca.pem`
- **Windows**: `C:\ProgramData\Bitwarden\bwac\ad-ca.pem`

On Linux and macOS, for example:

```bash
sudo install -m 0644 -o root -g root ad-ca.pem /etc/bwac/ad-ca.pem
```

Only ever share the certificate. Never export the certificate's private key.

## Create a service account

The Access Connector signs in to the domain as a service account. The account only needs to reset passwords in one OU.

> [!WARNING] Never use a Domain Admin account
> Create a dedicated service account for the Access Connector, and store its password only on the Access Connector host. This account can reset passwords in your domain.

Keep the accounts you want to rotate in one OU, and don't put administrator accounts in it.

1. In **Active Directory Users and Computers**, create a user account for the Access Connector, for example `svc-bw-rotation`. Give it a long, random password.
2. Open the account's **Properties** and select the **Account** tab. Check that **Account expires** is set to **Never**.
3. Copy the account's distinguished name, for example `CN=svc-bw-rotation,OU=Service Accounts,DC=corp,DC=example,DC=com`.
4. Copy the distinguished name of the OU that holds the accounts you want to rotate, for example `OU=Privileged Service Accounts,DC=corp,DC=example,DC=com`.

> [!NOTE] Accounts in protected groups
> Active Directory regularly resets the permissions of members of protected groups, such as Domain Admins, so permissions delegated on an OU don't apply to them.

### Delegate password resets

The service account needs the **Reset Password** permission on user accounts in the OU. It also needs to read user accounts, which domain accounts can do by default. You can grant them with commands, or with the **Delegation of Control Wizard**.

**With commands** (grants only the permissions the Access Connector needs). In an elevated PowerShell window, run the following, replacing the OU and account name:

```plain text
$ou = 'OU=Privileged Service Accounts,DC=corp,DC=example,DC=com'
$who = 'CORP\svc-bw-rotation'
dsacls $ou /I:S /G "${who}:CA;Reset Password;user"
```

**With the wizard**:

1. Right-click the OU and select **Delegate Control**, then select **Next**.
2. Select **Add**, choose the service account, and select **Next**.
3. Select **Reset user passwords and force password change at next logon**, then select **Next** and **Finish**.

The wizard also lets the service account set **User must change password at next logon** on accounts in the OU. The Access Connector doesn't need that permission and never uses it.

## Set up rotation

1. Create a [target system](https://bitwarden.com/help/password-rotation/#create-a-target-system/) with the **Active Directory** system type. To change it later, see [Manage target system settings](https://bitwarden.com/help/password-rotation/#manage-target-system-settings/).
2. Add the following settings for the target system to the Access Connector. See [Give Access Connector access](https://bitwarden.com/help/password-rotation/#give-access-connector-access/).

 - `BWAC_<target_id>_LDAP_HOST`: The domain controller's host name, as it's listed on the domain controller's certificate, for example `dc1.corp.example.com`. Add `:port` if LDAPS doesn't use port `636`. IPv6 addresses aren't supported.
 - `BWAC_<target_id>_BIND_DN`: The service account's distinguished name.
 - `BWAC_<target_id>_BASE_DN`: The distinguished name of the OU you delegated. Accounts are only looked up under this DN.
 - `BWAC_<target_id>_BIND_PASSWORD`: The service account's password. Set it as an environment variable only, never in the configuration file.
 - `BWAC_CA_CERTIFICATE` (optional): The path to a PEM file on the Access Connector host that holds your certificate authority's certificates. The file can hold more than one certificate. They're added to the certificates the host already trusts and don't replace them.
3. Add managed credentials. For **Account ID**, enter the user's user principal name (UPN), for example `jdoe-admin@corp.example.com`, or their `sAMAccountName`, for example `jdoe-admin`. `CORP\jdoe-admin` and distinguished names aren't accepted. **End active sessions** isn't available for Active Directory.

If the Access Connector host can't look up the domain controller by name, add the domain controller to the host's `hosts` file.

Set `BWAC_<target_id>_BASE_DN` to the delegated OU, not a container above it. If the Access Connector finds an account outside the delegated OU, it can read the account but can't reset its password, and the rotation fails.

The generated password must meet your domain's password policy, including any fine-grained password policy that applies to the account. Otherwise the domain controller rejects it and the rotation fails.

## How rotations are verified

After a reset, the Access Connector signs in to the domain controller as the account with the new password. If it can't, the rotation fails and the vault item keeps its current password, which will no longer work in Active Directory. Check the [rotation history](https://bitwarden.com/help/password-rotation/#review-rotation-history/) for the failure, then reset the account's password in Active Directory and update the vault item.

A failed sign-in counts toward your domain's account lockout threshold.

> [!WARNING] Disabled and locked-out accounts
> Don't rotate disabled or locked-out accounts. The reset succeeds but the check can't, so the Access Connector retries and resets the password again each time. The vault item isn't updated.

## What rotation doesn't end

Rotation changes the password, but doesn't end access that was granted with the old one:

- **Kerberos tickets** issued before the rotation stay valid until they expire.
- **The previous password** can still be used for network access over NTLM for a short time after the rotation, 5 minutes by default on current Windows Server versions. This is Active Directory's `OldPasswordAllowedPeriod` setting. For a hard cut-off, shorten it on your domain controllers. See Microsoft's [Setting in NTLM network authentication behavior allows the use of the previous password](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/new-setting-modifies-ntlm-network-authentication).

If you use **Rotate when access ends**, a user whose access has ended may be able to use the old password until this period is over.

## Troubleshooting

| What you see | Likely cause |
|------|------|
| The target system didn't respond | The domain controller is unreachable, or the Access Connector doesn't trust its LDAPS certificate. Check `BWAC_<target_id>_LDAP_HOST` and `BWAC_<target_id>_CA_CERTIFICATE`. |
| LDAP result code 49 | `BWAC_<target_id>_BIND_DN` or `BWAC_<target_id>_BIND_PASSWORD` is wrong, or the account couldn't sign in with its new password. |
| LDAP result code 50 | The account is outside the OU the service account was delegated on. Check `BWAC_<target_id>_BASE_DN`. |
| LDAP result code 53 | The generated password doesn't meet the domain's password policy. |
