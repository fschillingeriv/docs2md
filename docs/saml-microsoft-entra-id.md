---
URL: https://bitwarden.com/help/saml-microsoft-entra-id/
---

# Microsoft Entra ID SAML

This article contains **Azure-specific** help for configuring Login with SSO via SAML 2.0. For help configuring login with SSO for another IdP, refer to [SAML 2.0 Configuration](https://bitwarden.com/help/configure-sso-saml/).

Configuration involves working simultaneously with the Bitwarden web app and the Azure Portal. As you proceed, we recommend having both readily available and completing steps in the order they are documented.

> [!TIP] Entra ID Soft Guide
> **Already an expert?** Skip the instructions in this article and download the quick configuration guide to setup SSO and SCIM with Entra ID.
> 
> ⬇️ [Quick reference guide](https://bitwarden.com/assets/1Qe8NasMRjmKyO575a9i5w/7b8fb2eb28b1939149868eca0ca38797/entra-id-guide.pdf)

## Open SSO in the web app

Log in to the Bitwarden web app and open the Admin Console using the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*

Open the Admin Console's **Settings** → **Single sign-on** screen:

![Single sign-on setup](https://bitwarden.com/assets/20720mRAluo6crSdTiYJrn/bb401dd7f7f22823e78de95ef35169f1/2026-10-06_09-29-24.png)
*Single sign-on setup*

If you haven't already, create a unique **SSO identifier**for your organization and select **SAML**from the the **Type**dropdown. Keep this screen open for easy reference.

You can turn off the **Set a unique SP entity ID**option at this stage if you wish. Doing so will remove your organization ID from your SP entity ID value, however in almost all cases it is recommended to leave this option on.

> [!TIP] Self-hosting, use alternative Member Decryption Options.
> There are alternative **Member decryption options**. Learn how to get started using [SSO with trusted devices](https://bitwarden.com/help/about-trusted-devices/) or [Key Connector](https://bitwarden.com/help/about-key-connector/).

## Create an enterprise application

In the Azure Portal, navigate to **Microsoft Entra ID** and select **Enterprise applications** from the navigation menu:

![Enterprise applications ](https://bitwarden.com/assets/69h0vJlyvkF5J6tsKfQ7jd/4994ed3200bdce4b5faea87e1ac2de83/Enterprise_application.png)

Select the + **New application** button:

![Create new application ](https://bitwarden.com/assets/7f6vbFmJRpfwDXbjHNKp1i/c314ef0bcbb68306858fa0f76da1e369/new_application.png)

On the Browse Microsoft Entra ID Gallery screen, select the + **Create your own application** button:

![Create your own application ](https://bitwarden.com/assets/6oF8nrPsl7riqg3jWFDk7N/5cf08062f5656e0aee44ea627a2071c5/Create_your_own_application.png)

On the Create your own application screen, give the application a unique, Bitwarden-specific name and select the (Non-gallery) option. Once you are finished, click the **Create** button.

### Enable single sign-on

From the Application Overview screen, select **Single sign-on** from the navigation:

![Configure Single sign-on ](https://bitwarden.com/assets/6Qn48f1wL7TLRfVfr2JG44/1db741ce68225229a69978bbf5a1c3ad/configure_single_sign_on.png)

On the Single Sign-On screen, select **SAML**.

## SAML setup

### Basic SAML configuration

Select the **Edit** button and configure the following fields:

| **Field** | **Description** |
|------|------|
| Identifier (Entity ID) | Set this field to the pre-generated **SP Entity ID**. This automatically-generated value can be copied from the Admin Console's **Settings** → **Single sign-on** screen and will vary based on your setup. |
| Reply URL (Assertion Consumer Service URL) | Set this field to the pre-generated **Assertion Consumer Service (ACS) URL**. This automatically-generated value can be copied from the Admin Console's **Settings** → **Single sign-on** screen and will vary based on your setup. |
| Sign on URL | Set this field to the login URL from which users will access Bitwarden. For cloud-hosted customers, this is `https://vault.bitwarden.com/#/sso` or `https://vault.bitwarden.eu/#/sso`. For self-hosted instances, this is determined by you [configured server URL](https://bitwarden.com/help/install-on-premise/#configure-your-domain/), for example `https://your-domain.com/#/sso`. |

### User attributes & claims

The default claims constructed by Azure may work with certain configurations, however, it is recommended to change the Unique User Identifier (Name ID) to `user.objectid` to avoid conflicts if non-static data such as an email or UPN change.

> [!NOTE] Change user attributes
> Bitwarden recommends mappings that differ from Microsoft Entra ID's. The default match on `userName` is mutable, so a later change (such as a rename, marriage, or domain migration) can silently orphan the user's Bitwarden account and trigger a duplicate invite. Incorrect mappings are a common cause of provisioning failure. 
> 
> Additionally, the `DisplayName` attribute can be used with a transformation of `user.firstname `and `user.surname` if your organization configures display names.
> 
> 
> ![Entra attributes and Claims](https://bitwarden.com/assets/37m8Of4BEjzqo0JxzmEYEA/81b591a99c11e729c2b06cabe2206c48/Screenshot_2026-09-14_at_16.14.42.png)
> *Entra attributes and Claims*

Select the **Edit** button and select the **Unique User Identifier (Name ID)** entry to edit the NameID claim:

![Unique User Identifier](https://bitwarden.com/assets/12hujApHx80QmzCJnfXXdY/92c9f14171f0f1934915bc1d05895eab/entrauuid.png)

Options include Default, Email Address, Persistent, Unspecified, and Windows qualified domain name. For more information, refer to [Microsoft Azure documentation](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-saml-claims-customization#editing-nameid).

### SAML signing certificate

Download the Base64 Certificate for use [during a later step](https://bitwarden.com/help/saml-microsoft-entra-id/#identity-provider-configuration/) from the **SAML Certificates** section of this page.

### Set up your application

Copy or take note of the **Login URL** and **Microsoft Entra ID Identifier** in this section for use [during a later step](https://bitwarden.com/help/saml-microsoft-entra-id/#identity-provider-configuration/):

![Azure URLs](https://bitwarden.com/assets/1NZm0dZkDOJ6UbUu5lgtex/427c7467486c8135d6f51d5fb158e7da/Azure_URLS.png)

> [!NOTE] Copy X509 Certificate from federation Metadata XML
> If you receive any key errors when logging in via SSO, try copying the X509 certificate information from the Federation Metadata XML file instead.

### Users and groups

Select **Users and groups** from the navigation:

![Assign users or groups ](https://bitwarden.com/assets/6hYTEc8obu4V8EYLx35iGY/027a0345a5743b75b7b964ac538b9504/az-assign.png)

Select the **Add user/group** button to assign access to the login with SSO application on a user or group-level.

## Back to the web app

At this point, you have configured everything you need within the context of the Azure Portal. Return to the Bitwarden web app to complete configuration.

The Single sign-on screen separates configuration into two sections:

- **SAML service provider configuration** will determine the format of SAML requests.
- **SAML identity provider configuration** will determine the format to expect for SAML responses.

### Service provider configuration

Configure the following fields:

| **Field** | **Description** |
|------|------|
| Name ID Format | By default, Azure will use email address. If you [changed this setting](https://bitwarden.com/help/saml-microsoft-entra-id/#user-attributes-claims/), select the corresponding value. Otherwise, set this field to **Unspecified**or **Email Address**. |
| Outbound Signing Algorithm | The algorithm Bitwarden will use to sign SAML requests. |
| Signing Behavior | Whether/when SAML requests will be signed. |
| Minimum Incoming Signing Algorithm | By default, Azure will sign with RSA SHA-256. Select `rsa-sha256 `from the dropdown. |
| Want Assertions Signed | Whether Bitwarden expects SAML assertions to be signed. |
| Validate Certificates | Check this box when using trusted and valid certificates from your IdP through a trusted CA. Self-signed certificates may fail unless proper trust chains are configured with the Bitwarden login with SSO docker image. |

When you are done with the service provider configuration, **Save** your work.

### Identity provider configuration

Identity provider configuration will often require you to refer back to the Azure Portal to retrieve application values:

| **Field** | **Description** |
|------|------|
| Entity ID | Enter your **Microsoft Entra ID Identifier**, retrieved from the Azure Portal's [Set up your application](https://bitwarden.com/help/saml-azure/#set-up-your-application/) section. This field is case sensitive. |
| Binding Type | Set to **HTTP POST**or **Redirect**. |
| Single Sign On Service URL | Enter your **Login URL**, retrieved from the Azure Portal's [Set up your application](https://bitwarden.com/help/saml-microsoft-entra-id/#set-up-your-application/) section. |
| Single Log Out Service URL | Login with SSO currently **does not**support SLO. This option is planned for future development, however you may preconfigure it with your **Logout URL**if you wish. |
| X509 Public Certificate | Paste the [downloaded certificate](https://bitwarden.com/help/saml-microsoft-entra-id/#saml-signing-certificate/), removing `-----BEGIN CERTIFICATE-----`  and `-----END CERTIFICATE-----` The certificate value is case sensitive, extra spaces, carriage returns, and other extraneous characters **will cause certificate validation to fail**. |
| Outbound Signing Algorithm | By default, Azure will sign with RSA SHA-256. Select `rsa-sha256 `from the dropdown. |
| Disable Outbound Logout Requests | Login with SSO currently **does not**support SLO. This option is planned for future development. |
| Want Authentication Requests Signed | Whether Azure expects SAML requests to be signed. |

> [!NOTE] X509 cert expiration
> When completing the X509 certificate, take note of the expiration date. Certificates will need to be renewed to prevent any disruptions in service to SSO end-users. If a certificate expires, Admin and Owner accounts can still log in with their email address and master password.

When you are done with the identity provider configuration, **Save** your work.

> [!TIP] Policies for SSO Guides
> You can require users to log in with SSO by activating the [single sign-on authentication policy](https://bitwarden.com/help/policies/#require-single-sign-on-authentication/).

## Test the configuration

Once your configuration is complete, test it by navigating to the Bitwarden login screen, entering your email address and selecting the **Use single sign-on** button:

![Log in to Bitwarden](https://bitwarden.com/assets/3BdlHeogd42LEoG06qROyQ/a9f5c45f187d73e9977289b848882ea3/2026-10-06_09-48-07.png)
*Log in to Bitwarden*

Enter the [configured SSO identifier](https://bitwarden.com/help/configure-sso-saml/#step-1-set-an-organization-identifier/) and select **Log In**. If your implementation is successfully configured, you will be redirected to the Microsoft login screen:

![Azure login screen ](https://bitwarden.com/assets/j1YuXioPGFIwxsqfxCrpm/d0185848b3812c22940c6c5956e0b2be/az-login.png)

After you authenticate with your Azure credentials, enter your Bitwarden master password to decrypt your vault!

> [!NOTE] Azure directory app registration
> Bitwarden does not support unsolicited responses, so initiating login from your IdP will result in an error. The SSO login flow must be initiated from Bitwarden. Entra ID SAML administrators can setup an Enterprise application for users to be directed to the Bitwarden SSO login page:
> 
> 1. Disable the existing Bitwarden button in the **All Applications** page by navigating to the current Bitwarden enterprise Application, selecting **Properties**, and setting the **Visible to users** option to **No**.
> 2. Create a new app registration by navigating to **Enterprise applications**and selecting **New application**.
> 3. Select **Create your own application**.
> 4. Provide a name for the application such as **Bitwarden**, then select **Integrate any other application you don't find in the gallery (Non-gallery)**. Once you have finished, select **Create**.
> 5. Once the app has been created, navigate to **Single sign-on** located on the navigation menu. Select **Linked**.
> 6. Add the following settings to the application:
> 
> 1. Set the **Sign on URL**to your Bitwarden client login page, such as `https://vault.bitwarden.com/#/sso`. Then, select **Save**.
> 2. You may change the logo for end-user recognition in **Properties**. You can retrieve the Bitwarden logo [here](https://github.com/bitwarden/brand).
> 
> Once this process has been completed, assigned users will have a Bitwarden application that will link them directly to the Bitwarden web vault SSO login page.
