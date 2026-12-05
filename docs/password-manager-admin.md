---
URL: https://bitwarden.com/help/courses/password-manager-admin/
---

# Enterprise Admin

Your biggest impact as an admin comes from making Bitwarden easy for others to adopt. This course covers setup, policy configuration, and onboarding strategies that turn password security into a daily habit for your company.

> [!TIP] Enterprise Admin
> The first few steps in the document assume you're going to create an organization. If you're joining an existing organization, skip down to **Or join an existing organization**.

## Demo

### Start a free trial (5 min)

Start your free trial to discover how Bitwarden can strengthen your organization's security posture with zero-knowledge encryption and seamless deployment.

[Embedded content componentCtaLink]

### Watch a demo (20 min)

[![Vimeo Video](https://vumbnail.com/734127077.jpg)](https://vimeo.com/734127077)
*[Watch on Vimeo](https://vimeo.com/734127077)*

**Video Chapters:**
Learn more about available Bitwarden plans [here](https://bitwarden.com/help/password-manager-plans/).

### Join a public training session (30 min)

Watch Bitwarden experts demonstrate security configurations, manage user permissions, and showcase Enterprise features live. See what's possible and get your questions answered!

[Embedded content componentCtaLink]

### Browse the technical deep dive library (20 min)

Check out the full library of Bitwarden Brilliance sessions.

[Embedded content componentCtaLink]

## Onboarding Resources

### Customer Success Hub

This resource hub provides IT and security leaders with a proven path to password security success, offering a curated set of guides, checklists, resources, and milestones.

[Embedded content componentCtaLink]

### Onboarding Playbook

This playbook provides IT administrators with a flexible roadmap for onboarding users to Bitwarden Password Manager across five key phases. While the phases are presented in sequence, they're not strictly linear. Many steps can happen in parallel based on your company's needs and timeline.

[Embedded content componentCtaLink]

### Customer Activation Kit

This comprehensive toolkit provides everything admins and IT teams need to build excitement, communicate password security benefits, and turn your end users into security champions. Whether you're rolling out to a small team or enterprise-wide deployment, these resources support successful adoption at any scale.

[Embedded content componentCtaLink]

### Member Signup Workflows

This document should be used to provide instructions to your users for signing up for Bitwarden. There are a number of different factors that will impact the exact steps your users need to take. Use this decision tree to help pick the correct option.

[Embedded content componentCtaLink]

## Get started

### Sign up for Bitwarden (2 min)

Bitwarden offers free accounts with no limits to the number of devices or number of logins you can use. [Get started today](https://bitwarden.com/go/start-free/).

### Choosing a Bitwarden server

When creating your Bitwarden account, you'll be asked to choose a [server region](https://bitwarden.com/help/server-geographies/): **bitwarden.com** (United States) or **bitwarden.eu** (European Union). This isn't a cosmetic setting; Bitwarden cloud servers are separate and your account only exists in the region where it was created. Your company's Vault will also have its own region, selected the same way when it's set up. When proceeding through the creation process, you'll want to confirm it matches your account's region, even if you plan to [self-host](https://bitwarden.com/help/self-host-bitwarden/) later.

### Your master password

During sign-up, you'll create a master password for logging in to Bitwarden. It's important that your master password is:

- **Memorable**: Bitwarden employees and systems have **no** knowledge of, way to retrieve, or way to reset your master password. **Do not forget your master password!**
- **Strong**: A longer, more complex, and unique password is the best way to protect your account. Bitwarden provides a free [password strength testing tool](https://bitwarden.com/password-strength/) to test the strength of some memorable passwords you are considering.

![Set master password](https://bitwarden.com/assets/2pST1WXY0Xk7GQ4GpwzELn/258a7524e9ecbfe25d2b3a4e455257c0/Set_master_password.png)

### Add a plan (2 min)

[Create your company's Vault](https://bitwarden.com/help/about-organizations/#create-an-organization/) by navigating to **Settings**then **Add plan** in the Bitwarden web app.

![Add a plan](https://bitwarden.com/assets/3eSqWiTIuPSFxXdo5AAjT9/a56345c66867dc93f60cf4c7bb655534/2026-10-05_11-57-32.png)

### Or join an existing Vault (1 min)

If your company's shared Vault has already been created, ask your IT team or your manager for information on how you're expected to join Bitwarden. There are three ways to gain access to an existing Vault:

- Accepting an [email invitation](https://bitwarden.com/help/getting-started-organizations/#accept/)
- [Logging in with your sign-on (SSO) account](https://bitwarden.com/help/using-sso/)
- Clicking a [designated link](https://bitwarden.com/help/managing-users/#tab-invite-by-link-1FpWqHUBGbhM3aGLCHtK6P/)

### Get to know the Admin Console (2 min)

Once created, you'll land in the Admin Console, which is the central hub for all things sharing and Vault administration. As the Vault's owner, you'll be able to see your Vault items and [Shared Folders](https://bitwarden.com/help/getting-started-organizations/#get-to-know-collections/), manage [Members](https://bitwarden.com/help/user-types-access-control/)**,** run [Reports](https://bitwarden.com/help/reports/), change [Billing](https://bitwarden.com/help/update-billing-info/) settings, and configure other Vault Settings.

![Admin Console in dropdown](https://bitwarden.com/assets/hzBuypc5ISzqC3jUmYbea/b9cc66b907935cc98349964d1d22105f/Admin_Console.png)

### Managing items and Shared folders (3 min)

As an admin or owner, you will likely be responsible for managing initial access to **vault items**, such as logins, cards, or identities for your team members. In Bitwarden, this is accomplished using **Shared folders**. 

A Shared folder groups related items so you can securely share them with other members of your organization. You can create items and assign them to one or more Shared folders: 

![Assign to shared folders in bulk](https://bitwarden.com/assets/1u6EPNgAlCnvC9DcmUIosQ/dc20796df6350c58c981e7da60bf0268/Assign_to_Shared_folder.png)

A few things to know about [**Shared folders**](https://bitwarden.com/help/about-shared-folders/):

- Items in a Shared folder belong to the organization vault, not to any one specific person.
- Organization-owned items **must** be assigned to at least one Shared folder, but may be assigned to more than one. It remains one item, so an edit shows up everywhere it's shared.
- Anyone with the **Manage shared folder**permission may decide who else can see the contents of that folder by assigning permissions to other Users or Groups, ensuring people only see the items they need. When you create a new Shared folder, you are automatically assigned this permission.

> [!TIP] Items can also be imported
> Data can also be imported directly to your organization! Learn how [here](https://bitwarden.com/help/import-to-org/#import-to-your-organization/).

### Policies, integrations, and more (2 min)

Enterprise Shared vaults provide powerful tools for improving your online security and integrating with existing workflows and tools. Some features you may manage as an administrator of your Shared vault include:

- Setting up [policies](https://bitwarden.com/help/policies/) to enforce security rules for users, such as mandating the use of two-step login
- Auditing which credentials [members have access to](https://bitwarden.com/help/reports/#member-access/)
- Integrating Bitwarden with your existing [SSO](https://bitwarden.com/help/about-sso/) workflow
- [Claiming your company's domain](https://bitwarden.com/help/claimed-domains/) for a seamless login experience
- [Setting up](https://bitwarden.com/help/setup-sso-with-trusted-devices/) device trust requirements for members or [approving](https://bitwarden.com/help/approve-a-trusted-device/) their devices
- Integrating Bitwarden with your existing SIEM tool, like [Microsoft Sentinel](https://bitwarden.com/help/microsoft-sentinel-siem/)

## Import your data

### Overview (1 min)

Import your company's passwords and data into Bitwarden for secure scalable sharing and autofill across your team. Choose an import method below based on your preferred Bitwarden client. 

Prefer reading? Read the full [documentation](https://bitwarden.com/help/import-data/).

### Web App (1 min)

[![Vimeo Video](https://vumbnail.com/1246397580.jpg)](https://vimeo.com/1246397580)
*[Watch on Vimeo](https://vimeo.com/1246397580)*

### Command Line Interface (1 min)

[Learn](https://bitwarden.com/help/import-data/#tab-cli-5ALQx9afSqWXX9jfXsY5sb/) how to import data into your vault with the Bitwarden CLI.

### From a custom file (1 min)

[![Vimeo Video](https://vumbnail.com/1246397583.jpg)](https://vimeo.com/1246397583)
*[Watch on Vimeo](https://vimeo.com/1246397583)*

**Video Chapters:**
Learn [how to import](https://bitwarden.com/help/condition-bitwarden-import/) your passwords and other data from a custom file.

[Embedded content componentCtaLink]

## Managing Users

### Managing members and groups (2 min)

As an owner or admin, you may also be responsible for managing members of your team or your company more broadly. Members can be added to your organization:

- Directly from the Admin Console's **Members** page ([learn more](https://bitwarden.com/help/managing-users/#invite/)).
- By integrating Bitwarden with your IdP using [SCIM](https://bitwarden.com/help/about-scim/)or with your directory service using [Bitwarden Directory Connector](https://bitwarden.com/help/directory-sync/).

Members can be assigned access to Shared folders in order to control the vault data they have access to and so can [**groups**](https://bitwarden.com/help/about-groups/). Groups relate together individual members and provide a scalable way to assign Shared folder permissions in bulk:

![Create a group](https://bitwarden.com/assets/FefJG4qBRiWkTzsxBKfm6/cb530424f2ae7a583cb2ccd59771785e/2026-10-05_10-56-34.png)

### SSO with Trusted Devices workflow (2 min)

[![Vimeo Video](https://vumbnail.com/1246397611.jpg)](https://vimeo.com/1246397611)
*[Watch on Vimeo](https://vimeo.com/1246397611)*

### Claim your domain (2 min)

[![Vimeo Video](https://vumbnail.com/1246397563.jpg)](https://vimeo.com/1246397563)
*[Watch on Vimeo](https://vimeo.com/1246397563)*

Simplify the SSO process for your team by [claiming your domain](https://bitwarden.com/help/claimed-domains/).

## Policies

### Data Ownership: Enhanced reporting & succession ( 1 min)

[![Vimeo Video](https://vumbnail.com/1233855981.jpg)](https://vimeo.com/1233855981)
*[Watch on Vimeo](https://vimeo.com/1233855981)*

**Video Chapters:**
Learn how to enable the Enterprise Policy 'Centralize organization ownership' for improved risk analysis and succession management.

### Account Recovery (1 min)

[![Vimeo Video](https://vumbnail.com/1246397565.jpg)](https://vimeo.com/1246397565)
*[Watch on Vimeo](https://vimeo.com/1246397565)*

### Free Families Plan (2 min)

Free Bitwarden Families plans are enabled by default and can be [disabled](https://bitwarden.com/help/policies/#remove-free-bitwarden-families-sponsorship/) in your organization settings.

[![Vimeo Video](https://vumbnail.com/828094070.jpg)](https://vimeo.com/828094070)
*[Watch on Vimeo](https://vimeo.com/828094070)*

**Video Chapters:**
Your company may offer a [free Bitwarden Families plan](https://bitwarden.com/help/families-for-enterprise/) (separate from work) to secure personal passwords and share with up to 5 additional people, providing around-the-clock security.

Courses are also available for [individuals](https://bitwarden.com/help/courses/password-manager-personal/), [family admins](https://bitwarden.com/help/courses/password-manager-family-admin/) and [family members](https://bitwarden.com/help/courses/password-manager-family-member/).

## Reporting

### Access Intelligence (2 min)

[![Vimeo Video](https://vumbnail.com/1246397550.jpg)](https://vimeo.com/1246397550)
*[Watch on Vimeo](https://vimeo.com/1246397550)*

## Support

### Ask Ai

Find answers instantly with **Bitwarden Ask AI**. 

[Embedded content componentCtaLink]

### Ask the Community

Connect with experienced Bitwarden users who share tips and solve problems together. Ask questions on the [Community Forums](https://community.bitwarden.com/c/support/pm-ask-the-community/) or [Reddit](https://www.reddit.com/r/Bitwarden/new/).

### Contact Support

Running into a technical issue or have account questions? Contact the Bitwarden support team for direct assistance.

[Embedded content componentCtaLink]
