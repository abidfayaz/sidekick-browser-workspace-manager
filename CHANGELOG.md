# Changelog

## v1.0.1 Beta

Privacy, user control and safety corrections. No new features.

### Changed

- Website icons now come from Chrome's local icon store instead of Google's favicon service
- Stored Google icon links on Read Later items are removed on upgrade
- Testing a Groq key no longer turns on AI Mode; turning it on is a separate choice
- Onboarding and Settings explain that some AI requests are automatic
- Corrected the onboarding privacy statement

### Security

- Reading Mode now filters article HTML. In a test of v1.0, a crafted page redirected the Reading Mode tab to another site and added embedded content and stylesheets to it. The injected scripts did not run.

### Known issue

- The 5-minute pass can end early when the extension's background process goes idle (also present in v1.0)

### Checked

- 111 unit tests
- Scripted browser checks in isolated headless Chrome with local test pages and a simulated Groq service

## v1.0 Beta

Initial beta version of Sidekick.

### Added

- New tab dashboard
- Daily focus
- Task creation
- Command search
- Tab and history search
- Bookmark search
- Recently closed tabs
- Read Later
- Reading Mode
- Focus Mode
- Site blocking
- Temporary 5-minute pass
- Browser Health score
- Tab Triage
- Duplicate tab cleanup
- Review-before-closing safety
- Save Workspace
- Resume Workspace
- Delete Workspace
- Optional AI Workspace Summary
- Optional AI text explanation
- Optional AI jargon explanation
- Optional Ask across tabs

### Listed as tested at release

- Workspace save and resume
- Tab Triage
- Duplicate cleanup
- Focus blocking
- Temporary pass
- AI Mode setup
- Browser Health score
