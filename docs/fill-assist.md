---
URL: https://bitwarden.com/help/fill-assist/
---

# Fill Assist

Fill assist **improves autofill accuracy on a Bitwarden-curated selection of websites**, those known to widely cause autofill issues for users, by providing human-written and reviewed instructions that your browser extension can use to determine how to autofill credentials.

Often, websites cause autofill issues because they deviate from a widely-adopted set of norms found in the code for login or account creation forms. Fill assist solves this problem by allowing Bitwarden to identify sites that behave differently and create custom instructions for how browser extensions should autofill on those sites.

## Turn on fill assist

Fill assist can be turned on for Bitwarden browser extensions from the **Settings** → **Autofill** menu and is available for all users on version 2026.6.0 or later. 

> [!NOTE] Fill assist, keep reading for more details.
> No further action is required! Once turned on, you should observe better autofill performance on sites included in the curated list. The rest of the article covers more detail about how fill assist works.

If a shared vault you're a member of has turned on the [Activate fill assist policy](https://bitwarden.com/help/policies/#enable-fill-assist/), your fill assist setting may already reflect a default choice set by your administrators. This is a default for members who haven't chosen a setting themselves. Once you turn fill assist on or off yourself, your choice takes over.

Because fill assist is one method for facilitating easier autofill, [custom fields](https://bitwarden.com/help/custom-fields/) are superseded by sites that are fill assisted.

## How it works

Powered by the [Map the Web](https://github.com/bitwarden/map-the-web/) project, fill assist is one of several tools built to resolve autofill issues. It does this by substituting the default autofill logic with human-written and reviewed instructions for how autofill should behave on any site that it supports. Let's break that down:

- **Supported sites**: Fill assist only steps in when the site you're browsing is included in the maps; typically, these are websites that are broadly reported to cause autofill issues for Bitwarden users.
- **Organization-supplied rules**: Optionally, organizations can replace the Bitwarden-curated maps with their own [custom maps](https://bitwarden.com/help/custom-fill-assist-rules/) to expand coverage to the websites and applications that members use most often.
- **Substituting for default logic**: When autofilling on one of those supported sites, fill assist instructs browser extensions to ignore the typical heuristics, including user-created [custom fields](https://bitwarden.com/help/custom-fields/), that they look in favor of a more targeted alternative. If the site's instructions no longer match the page, the browser extension will fall back to its default autofill logic.
- **Human-written instructions**: Fill assist uses a map of CSS selectors, that has been written and reviewed by humans, to describe where Bitwarden should autofill which credentials on a fill assisted site.

Those maps are retrieved by your browser extension client on every sync or every 6 hours in order to keep up-to-date with the latest fill assist instructions. As a result, there are two key things to note:

- **Data privacy**: Once retrieved, your browser extension stores this file locally so that **no data needs to be or is sent to Bitwarden** when an autofill action uses a fill assist.
- **Independent of client release**: Because the browser extension recurrently retrieves the latest map, you won't need to wait for a client release in order for a new or updated instruction to take effect.

### Report an issue

Please also note that, because fill assist instructions are targeted on specific CSS selectors on a form, they are liable to stop working when the maintainers of that website make changes. If a targeted field is missing, or the form contains fields that the instructions don't account for, Bitwarden uses default autofill for that page instead. If you're experiencing issues with fill assist:

- If you're a member of a shared vault, check with an admin before filing a report with Bitwarden. Your team may be using a custom ruleset that they manage.
- Otherwise, we encourage all users to continue to [report autofill issues](https://docs.google.com/forms/d/e/1FAIpQLSfkxh1w6vK8fLYwAbAAEVhvhMAJwfFNDtYtPUVk1y5WTHvJmQ/viewform), as some reports may be good candidates for updating or adding fill assist instructions.
