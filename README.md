<p align="center">
  <img src="icons/icon128.png" width="84" alt="DevStyle logo">
</p>

<h1 align="center">DevStyle: ready to install</h1>

<p align="center">
  <b>Edit any website live, like Figma on top of the page.</b><br>
  This repo is the ready-to-use DevStyle extension: download it, load it in Chrome, done. No setup, no build.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.7.2-4f46e5" alt="Version 2.7.2">
  <img src="https://img.shields.io/badge/Chrome%20%26%20Edge-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white" alt="Chrome and Edge">
  <img src="https://img.shields.io/badge/price-free-22c55e" alt="Free">
</p>

<p align="center">
  <a href="#install-in-6-steps"><b>Install</b></a> ·
  <a href="#update-to-a-new-version"><b>Update</b></a> ·
  <a href="https://github.com/Yashraj-sunilyadav/devstyle"><b>Source code and contributing →</b></a>
</p>

<p align="center">
  <img src="docs/screenshots/panel-light.png" width="240" alt="Edit tab">
  <img src="docs/screenshots/code-tab.png" width="240" alt="Code tab">
  <img src="docs/screenshots/export-tab.png" width="240" alt="Export tab">
</p>

> **Want to change the code, report a bug or contribute?**
> This repo only holds the built extension. The source code, issues and pull requests live in the main repo:
> **[github.com/Yashraj-sunilyadav/devstyle](https://github.com/Yashraj-sunilyadav/devstyle)**

---

## Contents

1. [What DevStyle does](#what-devstyle-does)
2. [Install in 6 steps](#install-in-6-steps)
3. [Start using it](#start-using-it)
4. [Update to a new version](#update-to-a-new-version)
5. [Something not working?](#something-not-working)
6. [All versions](#all-versions)
7. [Edit the code or contribute](#edit-the-code-or-contribute)

---

## What DevStyle does

- **Edit live:** click any element on any website and change its layout, fonts, colors, spacing, borders, text or HTML.
- **Get the code:** copy your changes as CSS, Tailwind, Bootstrap or React.
- **Export:** download the page's images, SVGs and fonts, save a full-page screenshot, or extract the site's design system as a `DESIGN.md` for ChatGPT or Claude.

Free, and nothing is sent anywhere. Your edits stay in your browser.

---

## Install in 6 steps

> About a minute. Works in **Chrome**, **Edge**, **Brave** and other Chromium browsers.

### 1. Download the extension

On this page, click the green **Code** button → **Download ZIP**.

<img src="docs/install/step-1.png" width="720" alt="Step 1: Code, then Download ZIP">

### 2. Unzip it

Right-click `devstyle-extension-main.zip` → **Extract All…** (Mac: double-click). Keep the folder somewhere safe: Chrome loads DevStyle from it, so don't delete it.

> Windows sometimes makes a folder inside a folder (`devstyle-extension-main\devstyle-extension-main`). Use the one that **directly contains `manifest.json`**.

<img src="docs/install/step-2.png" width="720" alt="Step 2: extract the zip">

### 3. Open the extensions page

Type **`chrome://extensions`** in the address bar and press Enter (Edge: `edge://extensions`, Brave: `brave://extensions`).

<img src="docs/install/step-3.png" width="720" alt="Step 3: open chrome://extensions">

### 4. Turn on Developer mode

Use the switch in the **top-right corner**. In Edge it's in the left sidebar.

<img src="docs/install/step-4.png" width="720" alt="Step 4: turn on Developer mode">

### 5. Click "Load unpacked"

Choose the folder from step 2, the one with `manifest.json` in it. DevStyle appears in your extensions.

<img src="docs/install/step-5.png" width="720" alt="Step 5: Load unpacked">

### 6. Pin it and start

Click the 🧩 puzzle icon in the toolbar and pin **DevStyle**.

<img src="docs/install/step-6.png" width="720" alt="Step 6: pin and start">

---

## Start using it

1. Open any website and press **`Ctrl+Shift+E`** (`⌘+Shift+E` on Mac), or click DevStyle → **Inspect Element**.
2. Click any element on the page.
3. **Edit** tab: change styles. Double-click text to rewrite it.
4. **Code** tab: see the code as CSS, Tailwind, Bootstrap or React.
5. **Export** tab: assets, full-page image, design system.
6. Press **Copy CSS** and paste it into your project.

---

## Update to a new version

1. Download the ZIP again (step 1) and unzip it.
2. Replace the files in your DevStyle folder with the new ones.
3. Open `chrome://extensions` and press **↻** on DevStyle.

Your saved edits and settings are kept.

---

## Something not working?

- **"Manifest file is missing or unreadable":** you picked the wrong folder. Choose the one that directly contains `manifest.json`.
- **Nothing happens on a page:** browsers block extensions on their own pages (`chrome://…`, the Chrome Web Store, the new tab page). Try any normal website.
- **Full page image says "Chrome needs a click first":** start DevStyle with the toolbar icon or `Ctrl+Shift+E`, then try again.
- **Still stuck?** [Open an issue in the main repo](https://github.com/Yashraj-sunilyadav/devstyle/issues).

---

## All versions

Every version is its own commit and tag. Download any of them, then install it the same way (steps 2–6).

| Version | Download | Browse |
|---|---|---|
| **2.7.2** (latest) | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.7.2.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.7.2) |
| **2.7.1** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.7.1.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.7.1) |
| **2.7.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.7.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.7.0) |
| **2.6.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.6.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.6.0) |
| **2.5.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.5.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.5.0) |
| **2.4.2** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.4.2.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.4.2) |
| **2.4.1** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.4.1.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.4.1) |
| **2.4.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.4.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.4.0) |
| **2.3.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.3.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.3.0) |
| **2.2.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.2.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.2.0) |
| **2.1.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.1.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.1.0) |
| **2.0.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v2.0.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v2.0.0) |
| **1.4.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v1.4.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v1.4.0) |
| **1.3.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v1.3.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v1.3.0) |
| **1.2.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v1.2.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v1.2.0) |
| **1.0.0** | [Download ZIP](https://github.com/Yashraj-sunilyadav/devstyle-extension/archive/refs/tags/v1.0.0.zip) | [Files](https://github.com/Yashraj-sunilyadav/devstyle-extension/tree/v1.0.0) |

---

## Edit the code or contribute

This repo is built automatically from the main repo, so changes here would be overwritten.

To edit DevStyle, fix a bug or add a feature, go to **[Yashraj-sunilyadav/devstyle](https://github.com/Yashraj-sunilyadav/devstyle)**:

- the full source code (`src/`), split into one file per feature
- build and test it: `npm install`, `npm run build`, `npm test`
- [report bugs or suggest features](https://github.com/Yashraj-sunilyadav/devstyle/issues)
- pull requests are welcome

If DevStyle helps you, a ⭐ on the [main repo](https://github.com/Yashraj-sunilyadav/devstyle) helps others find it.

---

<p align="center">
  <a href="PRIVACY.md">Privacy policy</a> · MIT License<br>
  <b>Developed by <a href="https://www.yazzh.online/">Yazzh</a></b>
</p>
