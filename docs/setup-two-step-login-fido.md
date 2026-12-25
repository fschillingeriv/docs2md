---
URL: https://bitwarden.com/help/setup-two-step-login-fido/
---

# Passkey Two-Step Login

> [!NOTE] Autofill vs. Log in with Passkeys
> Bitwarden offers three passkey features:
> 
> - [Save and autofill passkeys](https://bitwarden.com/help/storing-passkeys/) for other services from your Bitwarden vault.
> - Use [passkeys to log in and unlock](https://bitwarden.com/help/login-with-passkeys/) your Bitwarden account.*
> - Use [passkeys for 2FA](https://bitwarden.com/help/setup-two-step-login-fido/) to protect your Bitwarden account.*
> 
> * Some authenticators, notably Windows Hello, will not allow you to use a passkey for both login and 2FA.

> [!NOTE] Updated passkey setting
> Starting with version 2026.11.2, Bitwarden supports P-384 and P-521 elliptic curve keys for passkeys used to log in to Bitwarden or for two-step login.

Two-step login using FIDO2 WebAuthn credentials is available for free to all Bitwarden users. Any FIDO2 WebAuthn Certified credentials can be used, including security keys such as YubiKeys, SoloKeys, and Nitrokeys, as well as native biometrics options like Windows Hello. On macOS, non-security keys like TouchID are not currently supported.

> [!TIP] U2F to WebAuthn
> All new FIDO keys set up with Bitwarden are registered as WebAuthn keys. If you have a registered FIDO key that is marked **(Migrated from FIDO)** in the Two-step Login → Manage FIDO2 WebAuthn view of the web app, it is a U2F key and should be removed and re-registered to automatically set the key up with WebAuthn. Bitwarden will begin phasing out support for **(Migrated from FIDO)** U2F keys in 2025.

FIDO2 WebAuthn is compatible with most Bitwarden applications. If you wish to use a version that doesn’t support it, ensure you turn on an alternative two-step login method. Supported applications include:

- **Web vault** on a device with a [FIDO2-supported browser](https://fidoalliance.org/fido2/fido2-web-authentication-webauthn/).
- **Browser extensions** for a [FIDO2-supported browser](https://fidoalliance.org/fido2/fido2-web-authentication-webauthn/).
- **Mobile apps** for Android and iOS 13.3+ with a [FIDO2-supported browser](https://fidoalliance.org/fido2/fido2-web-authentication-webauthn/).
- **Desktop apps** on macOS, Windows 10+, and Linux.

> [!NOTE] Webauthn + Desktop + Self-Host Vulnerability
> Users of a self-hosted Bitwarden server may be susceptible to a phishing attack targeting passkey 2FA. An attacker who obtains a user's email address and master password could embed the Bitwarden passkey prompt on a malicious website and trick the victim into completing it, capturing the passkey authentication response and replaying it to gain account access.
> 
> To stay safe, always verify that you are on the correct Bitwarden domain before entering credentials or interacting with a passkey prompt. If something about a login or 2FA page seems unfamiliar, do not proceed.

## Set up FIDO2 WebAuthn

To enable two-step login using FIDO2 WebAuthn:

> [!WARNING] Losing 2FA Device (Generic)
> **Losing access to your two-step login device can permanently lock you out of your vault** unless you write down and keep your two-step login recovery code in a safe place or have an alternate two-step login method enabled and available.
> 
> [Get your recovery code](https://bitwarden.com/help/two-step-recovery-code/) from the **Two-step login** screen immediately after enabling any method. Additionally, users may create a Bitwarden [export](https://bitwarden.com/help/export-your-data/) to backup vault data.

1. Log in to the Bitwarden web app.
2. Go to **Settings** → **Security**→**Two-step login** from the navigation:

![Two-step login settings](https://bitwarden.com/assets/2IjxRoQwl1powHRhah6Bq/d6fa71f708e99ea901a3042e1875c2be/2026-11-02_09-36-01.png)
*Two-step login settings*
3. Locate the **Passkey** option and select **Manage**.
4. Enter your master password and select **Continue**.
5. Give your security key a **Name**.
6. Plug the security key into your device's USB port and select **Read Key**. If your security key has a button, touch it. A green ✓ **Check icon** next to your key will appear, confirming the passkey was read.

> [!NOTE] Windows Hello is FIDO2
> Some devices, including those with Windows Hello or macOS devices that support passkeys, are native FIDO2 authenticators that will offer these options as defaults. If you want to register a security key or other authenticator, you may need to select a **Try another way**, **Other Options**, or **Cancel** button to open up your other options.
7. Select **Save**. A green ✓ **Check icon** will indicate that two-step login via passkey is turned on.

Repeat this process to add up to five FIDO2 WebAuthn security keys or passkeys to your account. Bitwarden Premium accounts may add up to ten FIDO2 WebAuthn security keys or passkeys to an account. Learn more about [password manager plans](https://bitwarden.com/help/password-manager-plans/).

> [!NOTE] After activating 2FA, logout of sessions.
> To avoid getting locked out if something was misconfigured, keep your active web vault browser tab open while testing your new two-step login method. After confirming it works, log out from all of your Bitwarden apps to require two-step login for each. If you don’t log out manually, the apps will eventually log you out automatically.

## Use FIDO2 WebAuthn

The following assumes that **FIDO2 WebAuthn** is your [highest-priority enabled method](https://bitwarden.com/help/setup-two-step-login/#using-multiple-methods/). To access your vault using a FIDO2 WebAuthn device:

1. Log in to your Bitwarden vault and enter your email address and master password.

You will be prompted to read your security key, for example by inserting your security key into your device's USB port and tapping the button:

![FIDO2 prompt](https://bitwarden.com/assets/3RuttlEwwfVX3UJKA8GTFg/ab7e0ba835a7f42ea3f10369cb66c008/2025-03-25_10-28-20.png)

> [!TIP] Remember Me for 2FA
> Check the **Remember Me** box for Bitwarden to recognize your device for 30 days. Selecting this option means you won't be required to complete your two-step login step during that time.

You will not be required to complete your secondary two-step login setup to **unlock** your vault once logged in. For help configuring log out vs. lock behavior, see [vault timeout options](https://bitwarden.com/help/vault-timeout/).

## NFC troubleshooting

> [!TIP] 2FA, Use a physical plug
> Hardware security keys typically have a physical plug, which will work more reliably in cases where NFC is difficult.

If your YubiKey's NFC functionality isn't working properly:

##### Check that NFC is enabled:

1. Download [Yubico Authenticator](https://www.yubico.com/products/yubico-authenticator/).
2. Plug the YubiKey into your device.
3. Open the key in Yubico Authenticator and select **Toggle applications**.
4. Enable all NFC options that are available for your key. If there are no NFC options listed, your key may not support NFC.

##### (Android-only) Check the following:

- That you checked the **One of my keys supports NFC** checkbox during setup.
- That your Android device supports [NFC](https://en.wikipedia.org/wiki/List_of_NFC-enabled_mobile_devices) and is [known to work properly](https://forum.yubico.com/viewtopic1c5f.html?f=26&t=1302) with YubiKey NEO or YubiKey 5 NFC.
- That you have NFC enabled on your Android device (**Settings** → **More**).
- That your keyboard layout/format/mode is set to QWERTY.
