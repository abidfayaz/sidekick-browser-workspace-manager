# Sidekick Privacy Note

Applies to the v1.0 Beta release.

Sidekick has no account, no backend of its own, no analytics, no telemetry and no remote configuration. Product data is stored in your browser. It is **not** true that nothing leaves your device: the external requests are listed below, and some happen with AI Mode off.

## What is stored locally

Stored in Chrome extension storage: settings (including the name you enter and any weather location), daily focus, tasks, workspaces and their AI summaries, Read Later items, bookmark tags and order, the focus blocklist, a weather cache, a cache of jargon definitions (up to 500 entries, 30 days) and your Groq API key. Custom wallpapers are stored in the browser's IndexedDB.

Bookmarks you create through Sidekick are ordinary Chrome bookmarks, so Chrome may sync them according to your Chrome settings.

## External requests that do not depend on AI Mode

### Website icons (Google favicon service)

To show website icons, Sidekick requests images from `www.google.com/s2/favicons`. **The request includes the full page URL** when these lists are displayed:

- open-tab and history results in the new-tab search bar
- tab search and bookmark search in the popup
- the Ask tab list in the popup
- the new-tab bookmarks panel and bookmark command results
- Read Later items saved with the on-page assistant button

The recently closed list sends the domain only. Some other lists load a site's own icon address.

This happens by default. There is currently no setting to turn it off.

### Weather (only after you set a location)

- If you choose to use your device location, Chrome asks for permission and your coordinates are sent once to BigDataCloud (`api.bigdatacloud.net`) to find a place name.
- If you search for a city, the text you type is sent to Open-Meteo (`geocoding-api.open-meteo.com`).
- Once a location is saved, its coordinates are sent to Open-Meteo (`api.open-meteo.com`) for forecasts when the new tab loads and the cached forecast is more than 30 minutes old, or when you refresh.

### Pages you navigate to

Searches typed into the command bar open your selected search engine (Google, DuckDuckGo or Bing). Reading Mode may load images from the original article's servers.

## AI features (Groq)

AI Mode is off by default and requires your own Groq API key. If you test a valid key during onboarding, **AI Mode is turned on automatically**. In Settings you can turn it on or off yourself, and removing the key turns it off.

With AI Mode off, no tab or page content is sent to Groq. Pressing **Test key** sends your key to Groq to check it.

With AI Mode on, requests go to Groq (`api.groq.com`).

### Sent automatically or by an everyday action

| Feature | When it is sent | What is sent |
|---|---|---|
| Triage suggestions | When you open Tab Triage | Title, domain and **full URL** of the tabs in the current window |
| Workspace name suggestion | When the Save Work window opens without a preset name | Title and hostname of the tabs being saved |
| Bookmark search expansion | As you type in the popup bookmark search | The search text |
| Jargon explanation | When you hold Alt and rest the pointer on a word (uncached words only) | The word and up to 200 characters of surrounding text |
| Task splitting | When you press Enter or "Split into tasks" on text containing a comma, semicolon or line break, or longer than 80 characters | The task text |
| Read Later summary | When you use the right-click "Save to Read Later" menu item | Up to 6,000 characters of the page text |
| Tab grouping | When you use "Group tabs", including from the many-tabs notification (up to 60 unpinned tabs) | Tab titles and hostnames |

### Sent only when you ask for AI output

| Feature | What is sent |
|---|---|
| Explain selected text | The selection (up to 1,200 characters), page title and full URL |
| Ask across tabs | Your question, plus the title, full URL and up to 3,500 characters of visible text from each selected tab |
| AI Workspace Summary | Workspace name, note and focus text; each saved tab's title, domain and full URL; attached task text and Read Later titles |

URLs and page text can contain personal information, including identifiers or tokens in a web address. Check what is open before using AI features on sensitive pages. Groq's handling of the data is governed by Groq's own terms and privacy policy.

## API key storage

Your Groq key is kept in Chrome local extension storage. It is not synced by Sidekick, but it is **not encrypted**. Anyone with access to your browser profile may be able to read it. It is sent only to Groq. Use a key you can revoke.

## Browser permissions

| Permission | Used for |
|---|---|
| Access to all websites | On-page assistant, Explain, jargon help, Reading Mode, Ask across tabs, screenshots. A content script runs on web pages. |
| `tabs`, `tabGroups`, `activeTab` | Tab search, triage, grouping, workspaces |
| `scripting` | Reading text from tabs you select in Ask across tabs |
| `history` | History results in the new-tab search |
| `bookmarks` | Bookmark panel, search and saving |
| `sessions` | Recently closed tabs |
| `declarativeNetRequest` | Focus Mode site blocking |
| `storage` | Local product data |
| `downloads` | Saving screenshots |
| `notifications`, `alarms` | Many-tabs notification, ending the 5-minute pass |
| `contextMenus` | Right-click menu actions |
| `favicon` | Requested but not currently used |

## Known limitations

- The in-app onboarding says "Everything lives on this device". That is broader than the behaviour described here.
- Website icon requests send URLs to Google, even with AI Mode off.
- The API key is not encrypted.
- Reading Mode displays HTML extracted from the page without an additional sanitising step.
- Sidekick has not had an independent security or privacy review.
