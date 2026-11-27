# Sidekick — Privacy-first AI-assisted browser workspace manager

Sidekick is a Chrome extension that helps people reduce browser chaos, save work context, stay focused, and resume unfinished work later.

AI is optional. Saving and resuming workspaces, Tab Triage, Browser Health and Focus Mode work with AI off.

## Why I built this

Browser tabs are not just clutter.

They often represent unfinished work, research, reminders, useful links, and context people are afraid to lose.

Sidekick explores a simple product idea:

**Detect tab chaos → Clean tabs → Save work → Resume later → Optional AI summary**

## What Sidekick can do

### Start work
- Daily focus
- Tasks
- Command search
- New tab dashboard

### Find work
- Open tab search
- History search
- Bookmark search
- Recently closed tabs

### Clean work
- Browser Health score
- Tab Triage
- Duplicate tab cleanup
- Review-before-closing safety for risky tabs

### Save work
- Save Workspace
- Read Later
- Bookmarks
- Screenshots
- Workspace notes

### Resume work
- Workspace list
- Resume Workspace
- Delete Workspace
- Optional AI Workspace Summary

### Stay focused
- Focus Mode
- Site blocking
- Temporary 5-minute pass

### Optional AI features
- Explain selected text
- Jargon explanation
- Ask across tabs
- Workspace name suggestion
- Workspace summary
- Triage suggestions
- Task splitting
- Read Later page summary
- Tab grouping
- Bookmark search expansion

## Privacy at a glance

- No account required
- No analytics or telemetry
- Product data is stored in your browser
- AI Mode is off by default, needs your own Groq API key and turns on only when you choose
- With AI Mode on, **some AI requests are automatic**, for example when you open Tab Triage or Save Work
- Website icons come from Chrome's local icon store, not an external icon service
- Weather uses external location and forecast services once you set a location
- The Groq key is stored locally and is not encrypted

Read [PRIVACY.md](PRIVACY.md) for exactly what is sent, when, and which browser permissions are requested.

## Manual installation

Sidekick is currently shared as a manual install beta.

Please follow the install guide here:

[INSTALL.md](INSTALL.md)

## Optional AI setup

Sidekick works without AI.

To use AI features:

1. Create a Groq API key.
2. Open the Sidekick extension popup.
3. Go to Settings.
4. Paste your Groq key.
5. Test the key and save it.
6. Turn on AI Mode.

## Known limitations

- **The 5-minute pass can end early.** Chrome shuts down the extension's idle background process, and blocking can then resume before five minutes are up.
- After turning Focus Mode off or taking a pass, you may land on the site's home page instead of the exact page you requested.
- Manual install only. Not on the Chrome Web Store.
- No cloud sync or cross-device workspaces.
- AI features depend on Groq availability and its usage limits. With AI on, saving to Read Later from the right-click menu, tab grouping and task splitting wait for the AI response before finishing.
- Ask across tabs can report that nothing relevant was found if some AI requests fail on large selections.
- Reading Mode drops embedded video and audio.
- AI output quality has not been formally evaluated.
- No independent user testing or security review yet.
- This repository contains documentation and the release only, not the source code.

## Testing

For v1.0.1: 111 unit tests, plus scripted browser checks run with an AI coding assistant in an isolated headless Chrome, using local test pages and a simulated Groq service. These are not independent testing, customer validation or an evaluation of AI output. Manual testing by the builder informed the v1.0 fixes.

## Feedback

This is an early beta. I am sharing it to collect feedback and improve the product.

Please share feedback here:

https://docs.google.com/forms/d/e/1FAIpQLSfC0KfcUBlcVmrRTSQ2DKMXFl8_tSAphh2HKgRUr5wFbyOveg/viewform?usp=publish-editor

## Case study

Read the full product case study here:

https://www.notion.so/Sidekick-A-privacy-first-AI-assisted-browser-workspace-manager-3a5fe8d37d2380f3834ee8facb765fae?source=copy_link

## Status

Working beta, shared as a manual install through GitHub.
