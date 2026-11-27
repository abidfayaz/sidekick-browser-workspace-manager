# Sidekick Privacy Note

Applies to the v1.0.1 Beta release. The earlier v1.0 Beta requested website icons from Google using page URLs; update to v1.0.1 to stop that.

Sidekick has no account, no backend of its own, no analytics, no telemetry and no remote configuration. Product data is stored in your browser. It is **not** true that nothing leaves your device: the external requests are listed below, and some happen with AI Mode off.

## What is stored locally

Stored in Chrome extension storage: settings (including the name you enter and any weather location), daily focus, tasks, workspaces and their AI summaries, Read Later items, bookmark tags and order, the focus blocklist, a weather cache, a cache of jargon definitions (up to 500 entries, 30 days) and your Groq API key. Custom wallpapers are stored in the browser's IndexedDB.

Bookmarks you create through Sidekick are ordinary Chrome bookmarks, so Chrome may sync them according to your Chrome settings.

## External requests that do not depend on AI Mode

### Website icons

Website icons come from Chrome's built-in local icon store. Sidekick does not contact an external icon service. If Chrome has no icon for a page, a default icon is shown. Chrome's own network behaviour is outside Sidekick's control.

When you upgrade from v1.0, stored Google icon links on Read Later items are removed. Your items are kept.

### Weather (only after you set a location)

- If you choose to use your device location, Chrome asks for permission and your coordinates are sent once to BigDataCloud (`api.bigdatacloud.net`) to find a place name.
- If you search for a city, the text you type is sent to Open-Meteo (`geocoding-api.open-meteo.com`).
- Once a location is saved, its coordinates are sent to Open-Meteo (`api.open-meteo.com`) for forecasts when the new tab loads and the cached forecast is more than 30 minutes old, or when you refresh.

### Pages you navigate to

Searches typed into the command bar open your selected search engine (Google, DuckDuckGo or Bing). Reading Mode loads article images from the servers that host them.

## AI features (Groq)

AI Mode is off by default and requires your own Groq API key. Testing a key only checks it. **AI Mode turns on only when you choose to turn it on**, during onboarding or in Settings. Removing the key turns it off. If you used v1.0, where onboarding turned AI Mode on after a key test, your setting is kept, so check it in Settings.

Once AI Mode is on, there is no separate approval prompt for each feature.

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
| `favicon` | Showing website icons from Chrome's local store |

## Reading Mode

Extracted article HTML is filtered through an allowlist before display. Scripts, frames, forms, form fields, embedded media, redirects, stylesheets and inline styles are removed. Images and links are kept.

## Known limitations

- With AI Mode on, several requests are automatic, as listed above.
- The API key is not encrypted.
- Reading Mode images are fetched from third-party servers, which can see that request.
- Sidekick has not had an independent security or privacy review.
