---
URL: https://bitwarden.com/help/providers/
---

# Provider Portal Overview

> [!TIP] Provider Requirements
> Interested in becoming a Provider? To get started, we ask that:
> 
> - Your business has an active Enterprise plan.
> - Your business has a client ready to be onboarded under your Provider.
> 
> [Become a partner](https://bitwarden.com/partners/)

## What are Providers?

Providers are administration entities in Bitwarden that allow managed service providers (MSPs) to create and manage any number of [clients](https://bitwarden.com/help/providers/#client-organizations/) on behalf of individual business customers. Client management is easily accessible through the **Provider Portal**, available through the product switcher:

![Switch between products](https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png)
*Switch between products*

### What is the Provider Portal?

The Provider Portal is an all-in-one management experience that enables providers to manage customers' vaults and configurations at scale. The Provider Portal streamlines administration tasks by centralizing a dedicated space to access and support each client, or to create a new one:

![Provider Portal](https://bitwarden.com/assets/7AoSHeZgJJTBXQmpZ13UBr/9971530beac44f2bce4115dde3713f8b/2026-10-09_11-47-39.png)
*Provider Portal*

Providers are built with two distinct [user types](https://bitwarden.com/help/provider-users/#provider-user-types/):

- **Service users** can administer [client](https://bitwarden.com/help/providers/#client-organizations/).
- **Provider admins** can administer [clients](https://bitwarden.com/help/providers/#client-organizations/) and administer the Provider itself, including adding new service users to the team.

## Client organizations

Client organizations are any [organization](https://bitwarden.com/help/about-organizations/) that is attached to or administered by a [Provider](https://bitwarden.com/help/providers/#what-are-providers/). To your customers, there's no difference between a "client" organization and a "regular" organization except for who is conducting administration. 

All Provider members have access to all client organizations, however members of a client organization cannot see or access information about the Provider's other client organizations:

![Structure of a Provider ](https://bitwarden.com/assets/28M8mkU03SyVFq70ZgD0Bp/04e3c65eba73892ae3301d366ce97ce1/provider-diagram.png)

> [!NOTE] Provider credentials
> **As denoted in the above diagram**, if Providers want to use a shared vault to manage their own credentials, they **should not** include it as a client organization that is administered by the Provider.
> 
> Creating an independent organization for this case will ensure users can be given the appropriate [user types and access controls](https://bitwarden.com/help/user-types-access-control/) over credentials.

[Provider service users](https://bitwarden.com/help/provider-users/) also have a unique view, the**Admin Console**, where they can manage the items and members, run reporting, and configure settings:

![Client organization, Admin Console ](https://bitwarden.com/assets/5fXREt9aHmnVgLLRPBs8yg/9815860c01f09fec9fff071106c2fa4e/2026-10-09_11-58-45.png)
*Client organization, Admin Console *

Members who gain access to a shared vault through a client will find shared items in their **All items** view alongside personal items, as well as several methods for filtering the item list to only shared items or items in particular [shared folders](https://bitwarden.com/help/about-shared-folders/):

![Access a shared vault](https://bitwarden.com/assets/4D2tlh9YKPzDY20SYGVKcG/f4278fb2fb94bd4dc358b5bacb00c9ce/2026-10-05_11-42-22.png)
*Access a shared vault*

Once you have [contacted us](https://bitwarden.com/contact/) and been setup with a Provider by a member of the Bitwarden team, [start a client organization](https://bitwarden.com/help/client-org-setup/).
