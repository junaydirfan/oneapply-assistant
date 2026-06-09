# OneApply Assistant Browser Extension

Early access downloads for the OneApply browser extension while the official Chrome Web Store and Firefox Add-ons listings are in review.

The extension helps you capture job posts from the browser, send them to OneApply, and generate a tailored resume from the job page you are viewing.

[![Download OneApply Assistant](https://img.shields.io/badge/Download-OneApply%20Assistant-2ea44f?style=for-the-badge&logo=github)](https://github.com/junaydirfan/oneapply-assistant/releases)

## Get the Extension

Open the latest item on this repository's Releases page and download the file for your browser.

| Browser | Download |
| --- | --- |
| Chrome, Edge, Vivaldi, Brave, Chromium | `oneapply-assistant-chromium-<version>-store.zip` |
| Firefox, regular install | Signed `.xpi` when available |
| Firefox, temporary install | `oneapply-assistant-firefox-<version>-store.zip` |

This temporary release channel is for early users only. The easiest install path will be the official browser-store listing once review is complete.

## Before You Install

- You need a OneApply account.
- Keep the unzipped Chromium extension folder in a safe place. If you delete it, the browser cannot keep loading it.
- Firefox users should use a signed `.xpi` whenever one is available.

## Chrome, Edge, Vivaldi, Brave, or Chromium

1. Download `oneapply-assistant-chromium-<version>-store.zip` from the latest release.
2. Unzip it.
3. Open `chrome://extensions`.
4. Turn on Developer mode.
5. Click Load unpacked.
6. Select the unzipped folder that contains `manifest.json`.
7. Pin OneApply from the extensions menu.

To update later, download the new ZIP, replace the old unzipped folder, then click Reload on `chrome://extensions`.

## Firefox

Firefox release and beta builds require Mozilla-signed extensions for normal installation.

### Option 1: Signed XPI

If the release includes a signed `.xpi`:

1. Download the `.xpi`.
2. Open it in Firefox.
3. Confirm the install prompt.
4. Pin OneApply from the extensions menu.

### Option 2: Firefox ZIP

Use this if you want to try the extension while waiting for the signed Firefox install.

1. Download `oneapply-assistant-firefox-<version>-store.zip` from the latest release.
2. Unzip it.
3. Open `about:debugging#/runtime/this-firefox`.
4. Click Load Temporary Add-on.
5. Select `manifest.json` inside the unzipped folder.
6. Pin OneApply from the extensions menu if Firefox shows it there.

Temporary add-ons are for testing and may be removed when Firefox restarts. To use it again, return to `about:debugging#/runtime/this-firefox`, click Load Temporary Add-on, and select the same `manifest.json` file.

To update the Firefox ZIP, download the newer ZIP, unzip it, then load its `manifest.json` from `about:debugging#/runtime/this-firefox`.

## Common Fixes

If the extension says it is not connected, open OneApply in the same browser and sign in.

If a job page cannot be read, use the extension's Test read button first. You can still generate an application by pasting the job description in OneApply.

If the extension looks stale after generating an application, use the refresh button in the extension header.

## Proprietary Notice

OneApply is proprietary software. Downloading these release assets does not grant permission to copy, modify, redistribute, reverse engineer, or reuse the extension code. No open-source license is granted.

Browser extension packages contain web assets that can be inspected by the browser. They are provided only so early users can install and test OneApply before the official listings are approved.

## Official References

- [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [Managing GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- [Chrome extension distribution](https://developer.chrome.com/docs/extensions/how-to/distribute)
- [Chrome Load unpacked install](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked)
- [Firefox self-distribution](https://extensionworkshop.com/documentation/publish/self-distribution/)
- [Firefox temporary installation](https://extensionworkshop.com/documentation/develop/temporary-installation-in-firefox/)
- [Firefox signing with web-ext](https://extensionworkshop.com/documentation/develop/getting-started-with-web-ext/#sign-your-extension-for-self-distribution)
