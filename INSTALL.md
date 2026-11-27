# How to install Sidekick manually

Sidekick is currently shared as a manual install beta through GitHub.

This means you need to load it manually in Chrome. Please read [PRIVACY.md](PRIVACY.md) first.

## Step 1: Download and extract the ZIP

1. Go to the [v1.0.1 Beta release](https://github.com/abidfayaz/sidekick-browser-workspace-manager/releases/tag/v1.0.1-beta).
2. Download `sidekick-v1.0.1-beta.zip`.
3. Extract the ZIP.
4. Inside the extracted files, find the folder that **directly contains `manifest.json`**. It is named `chrome-mv3`.

Keep this folder in place after installing. Chrome loads the extension from it.

## Step 2: Open the Chrome Extensions page

Open Chrome and go to `chrome://extensions`.

## Step 3: Turn on Developer mode

Turn on **Developer mode**, usually shown at the top right.

## Step 4: Load the extension

1. Click **Load unpacked**.
2. Select the `chrome-mv3` folder, the one that directly contains `manifest.json`.
3. Click **Select Folder** or **Open**.

If Chrome reports that the manifest file is missing, you selected the wrong folder level.

## Step 5: Open a new tab

Sidekick should now replace your new tab page.

## Upgrading from v1.0

Chrome ties an unpacked extension's saved data to its folder location. To keep your settings, workspaces and Read Later items:

1. **Do not remove** Sidekick from `chrome://extensions`.
2. Extract the new ZIP somewhere temporary.
3. Delete the files inside your existing `chrome-mv3` folder, then copy the new `chrome-mv3` files into that same folder.
4. Click **Reload** on the Sidekick card in `chrome://extensions`. This step is required.
5. Check that the version shown is 0.1.1.

## Optional AI setup

Sidekick's core workflows work without AI.

To use AI features:

1. Open the Sidekick extension popup.
2. Go to **Settings**.
3. Add your Groq API key.
4. Test the key and save it.
5. Turn on **AI Mode**.

AI Mode turns on only when you choose. With it on, some requests to Groq are automatic. See [PRIVACY.md](PRIVACY.md). Your key is stored locally and is not encrypted.

## Important note

Because this is a manual beta, Chrome may show developer-mode warnings. This is expected for manually loaded extensions.

If anything does not work, please use the feedback form linked in the [README](README.md).
