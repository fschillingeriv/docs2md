---
URL: https://bitwarden.com/help/exclude-domains/
---

# Block Autosave on Specific Sites

Bitwarden browser extensions can be configured to exclude specific sites from triggering [autosave notifications](https://bitwarden.com/help/autosave-from-browser-extensions/). When a domain is in the **Excluded domains** list, Bitwarden won't issue any of the available notifications, including to save a new login, update an existing login, or to save or use a passkey:

![Ask to add login](https://bitwarden.com/assets/4vsurEuH5deik26BWn4n1p/82757186b081890fbe92b4d73baeae53/screenshot_7.png)

To configure excluded domains, navigate to **Settings** → **Notification** → **Excluded domains**:

![Excluded domains](https://bitwarden.com/assets/qUGIVQR379ac3R2dXdoy8/799329b995cff77d93c5c63b8a7b60ab/2026-10-23_11-07-32.png)
*Excluded domains*

Domain exclusion does not register "full" URLs, only the domain component. For example, `https://github.com/bitwarden/browser` resolves to `github.com` when saved, meaning that the browser extension would explicitly not offer to save credentials for GitHub.
