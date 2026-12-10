🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Passwords

### Your Nextcloud passwords in Firefox.

*Recognizes login forms, fills them in and saves new logins to the Passwords app of your own Nextcloud.* ⚡

![Platform](https://img.shields.io/badge/Platform-OS_Independent-0078D6) ![License](https://img.shields.io/badge/License-free-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-passwords/)

---

## 📖 About GLX Passwords

### Your Nextcloud passwords in Firefox

GLX Passwords connects Firefox with the Passwords app of your own Nextcloud. It recognizes login forms, including multi-step logins where user name and password come on separate pages, fills them in and offers to save new or changed logins. Your passwords stay in your own Nextcloud, encrypted, and are never sent anywhere else.

### Several accounts, folders and tags

Several accounts per website are supported: you pick the right one in a small selection window, save a login as a new entry or update an existing one. Logins can be sorted into folders and marked with tags, and the selection window shows tags and the first note line.

### Address data with one click

Personal data such as name, street, postcode or phone number for address forms is stored in your Nextcloud as well and filled only into clearly matching fields. If there are several values, you choose when you click into the field.

### Locked with a master password

A master password locks access until Firefox is closed. GLX Passwords runs alongside Firefox's own password manager without you having to change anything.

### Easy to set up

Clear settings with cards, several colour themes and built-in help. Connection, master password and import are at the top, everything else is explained step by step.

---

## 📸 Overview & Screenshots

### 1️⃣ Settings: Nextcloud connection, master password, Firefox import

<p align="center"><img src="screenshots/01-settings.jpg" alt="Settings: Nextcloud connection, master password, Firefox import" width="850"></p>

### 2️⃣ Save a new password straight from the toolbar

<p align="center"><img src="screenshots/02-new-password.jpg" alt="Save a new password straight from the toolbar" width="850"></p>

### 3️⃣ Toolbar window with connection status

<p align="center"><img src="screenshots/03-popup.jpg" alt="Toolbar window with connection status" width="850"></p>

### 4️⃣ Step-by-step guide for the Nextcloud connection

<p align="center"><img src="screenshots/04-help.jpg" alt="Step-by-step guide for the Nextcloud connection" width="850"></p>

### 5️⃣ Light colour scheme, log and site exceptions

<p align="center"><img src="screenshots/05-light-theme.jpg" alt="Light colour scheme, log and site exceptions" width="850"></p>

---

## ✨ Features

- 🚀 **Works with your own Nextcloud:** Uses the Passwords app of your Nextcloud as the safe store, nothing goes to third parties.
- 🧩 **Detects login forms:** Recognizes real login forms, also multi-step logins with user name and password on separate pages.
- ⚙️ **Fills in with one click:** Choose the right login and the fields are filled in.
- 🔒 **Several accounts per site:** Pick the right account in a selection window; save as a new entry or update an existing one.
- 📂 **Folders and tags:** Sort logins into folders, tag them when saving and filter by tag.
- ⚡ **Address data:** Name, street and other form data are stored and filled only into clearly matching fields.
- 🎨 **Choice for multiple values:** If there are several values for a field, you choose when you click into it.
- 🌍 **Master password lock:** Access stays locked until you enter the master password once per Firefox session.
- 🛠️ **Clear settings:** Connection, master password and import at the top, everything else in tidy cards with explanations.
- 📊 **Themes and help:** Several colour themes and built-in help.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

As of version **3.9.8** (2026-12-03).

### ☁️ Two server types

| Server type | How you connect | Where your passwords live |
|---|---|---|
| **Nextcloud Passwords** | Server address, user name and an **app password** from Nextcloud (Settings → Security → Devices & sessions) | In the Passwords app of your own Nextcloud |
| **GLX Cloud** | "Sign in via GLX Cloud" button: you confirm on your GLX Cloud sign-in page and the add-on stores the access itself | In the Password module of your GLX Cloud, encrypted in the **vault** |

- 🔐 GLX Cloud vault: unlocked with a separate **vault password** (not the cloud password). Encryption happens in the add-on with **PBKDF2-SHA256** and **AES-256-GCM**.
- 💾 Optionally save the vault password permanently (only the vault key is kept in the Firefox profile), or remove it again with "Forget vault on this PC".
- 🔓 If the vault is locked when you save, you unlock it right in the save bar ("Unlock and save").

### 🔑 Sign in, fill in, save

- 🧩 Detects login forms, including **multi-step logins** with user name and password on separate pages.
- 🚫 Fields for one-time codes (OTP, 2FA, TAN), captchas, coupons, IBAN/BIC and search boxes are deliberately **not** treated as login fields.
- 📋 **Suggestion list** when you click into the user name field: most recently used entries on top, **at most 8** at a time. Typing narrows the list, so everyone in the family finds their own account.
- 🗑️ Bin icon on every row: after a confirmation the entry goes to the Passwords app's trash, not gone for good.
- 💬 If there is nothing for a page yet, the list says so clearly.
- 💾 **Save bar** at the top right after logging in with new or changed data: choose name and target folder, save as a new entry or update an existing one. Then "Saved ✓" shows briefly.
- ⚠️ If saving fails, the bar names the reason (vault locked, server error, no connection). If the server does not answer, a message appears after **15 seconds**.
- ➕ Create a **new password** right in the toolbar window: website, user name, password, folder.
- 📂 **Folders and tags** for your logins.
- 🔕 **"Never ask here"** per site. The "Sites without prompt" list in the settings undoes it.
- 🧹 Optionally turn off **Firefox's form history** (the menu with the clock icon) on the fields GLX Passwords handles.
- 🤝 Runs alongside Firefox's own password manager without you changing anything.

### 🧾 User data: address forms in one click

GLX Passwords also fills in personal form data. It is stored in your Nextcloud in the folder **"Benutzer-Daten"**, as separate custom fields of the entry and also in its notes.

| Area | Fields |
|---|---|
| Person | Salutation, first name, middle name, last name, name, birthday |
| Company and address | Company, street, house number, address line 2, postcode, city, state, country |
| Contact | Email, phone, phone 2, website |

- 🖱️ Click into a data field to see your profile, **one click fills the whole form**. Number fields and drop-downs (e.g. country) are recognised too.
- 👨‍👩‍👧 **Several people**: every name gets its own profile, you pick the right person in the drop-down.
- ✏️ If you change a value later, the bar offers "Update" and only changes the affected fields.
- 🌐 User data works on **every site** with matching fields. A lone link field deliberately triggers nothing.

### 🔐 Master password (optional)

- Off by default. When switched on (at least **6 characters**) your access is stored encrypted; the master password itself is never saved.
- Unlock once per Firefox session, right in the website's login field or in the toolbar window. **"Lock now"** button.
- 🗝️ **Recovery key** (format `GLXPW-XXXX-…`): shown once, save it as a file or copy it. After use it is replaced by a new one.
- "Reset access" if nothing else works. Your passwords in the cloud are not affected.

### 📥 Import, back up, check

- 📥 **Import Firefox passwords**: pick the CSV file from `about:logins`, choose a target folder, "Check file" shows how many entries are new and how many are already in the cloud, then "Start import" with a progress bar. The file is only read in memory.
- 💾 **Back up settings**: export server, user name, app password, colour scheme and debug setting as a JSON file and import them again.
- 📋 **Log**: view, download as `.txt`, clear; optionally also in the toolbar window.

### 🎨 Colour schemes

**6 designs**: Dark (default), Light, Blue, Red, Green and Orange. They colour suggestion lists, save bars, toolbar window, settings and help.

### 📋 Key facts

| | |
|---|---|
| Browser | Firefox 140 or later, Firefox for Android 142 or later |
| Interface | German |
| Settings | Cards in up to 3 columns, explanations as tooltips on every heading |
| Help | Built-in guide with 14 sections, each jumps to the matching settings card |

### 🤝 Working with other GLX programs

- ☁️ **GLX Senden An** connects to the same Nextcloud, also with its own app password. You set up both add-ons the same way.

<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Firefox
- Your own Nextcloud with the Passwords app

---

## 🆓 Free

GLX Passwords is free. See [glx-tools.de](https://glx-tools.de/product/glx-passwords/).

---

## 🔐 Privacy

Passwords are stored only in your own Nextcloud and are never sent to third parties.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-passwords/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Passwords belongs to these GLX program groups:

**Firefox add-ons** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-firefox&type=repositories)
- [GLX Tab Zoom Manager](https://github.com/Dreamdancer100/GLX-Tab-Zoom-Manager) – Firefox add-on that remembers your zoom per web address
- [GLX Retrieve](https://github.com/Dreamdancer100/GLX-Retrieve) – Firefox add-on to restore closed tabs
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox add-on that sends images to your Nextcloud

**Nextcloud apps & helpers** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud app: one block list for all mail accounts
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud app that sorts and cleans up photo collections
- [GLX Fullscreen Apps](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps) – Nextcloud app: run apps in fullscreen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date
- [GLX Radio Nextcloud](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio) – internet radio inside your Nextcloud
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox add-on that sends images to your Nextcloud

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
