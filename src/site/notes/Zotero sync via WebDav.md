---
{"dg-publish":true,"permalink":"/zotero-sync-via-web-dav/","dg-note-properties":{"aliases":null,"Tipo":"Tutorial","Stato":null,"Parents":["[[Zotero]]"],"Children":null,"Siblings":null,"Cover":null,"tags":null}}
---

# [[Zotero sync via WebDav\|Zotero sync via WebDav]]


# Zotero Free Storage Expansion via Koofr (WebDAV)

Bypass Zotero's 300 MB storage limit by using **Koofr's 10 GB free WebDAV tier** for PDF attachment syncing while keeping native Zotero metadata sync intact.

> [!NOTE] Architecture Overview
> - **Data Syncing (Metadata, Notes, Tags):** Handled natively by Zotero Cloud (Free, unlimited items).
> - **File Syncing (PDFs, Attachments):** Routed through Koofr via WebDAV protocol (10 GB Free).
> - **Compatibility:** Works on Windows, Mac, Linux, and official Zotero iOS / iPadOS apps.

---

## Setup Steps

### Phase 1: Configure Free Koofr WebDAV Account

- [ ] **1. Create Koofr Account**
	- Sign up at [koofr.eu](https://koofr.eu/).
- [ ] **2. Create Target Folder**
	- Log into the Koofr web dashboard.
	- Create a folder named `zotero` at the root directory level.
- [ ] **3. Generate App Password**
	- Go to **Profile Icon** $\rightarrow$ **Settings** $\rightarrow$ **Preferences**.
	- Select **Password** on the left navigation bar.
	- Scroll down to **App Passwords**.
	- Type `Zotero` into the *Generate app password* field and click **Generate**.
	- Copy and store the generated password safely.

> [!WARNING] Important
> Use this generated **App Password** in Zotero, **NOT** your main Koofr login password.

---

### Phase 2: Configure Desktop Zotero Application

Apply these settings to Zotero on all desktop devices:

- [ ] **1. Access Settings**
	- Open Zotero $\rightarrow$ **Settings** (or **Preferences** on Mac).
- [ ] **2. Verify Data Sync**
	- Navigate to the **Sync** tab.
	- Ensure **Data Syncing** is logged in with your primary Zotero account.
- [ ] **3. Configure WebDAV File Syncing**
	- Under **File Syncing**, check **"Sync attachment files in My Library using"**.
	- Change the dropdown selection from `Zotero` to `WebDAV`.
	- Fill in the credentials:
		- **URL:** `https://app.koofr.net/dav/Koofr/`
		- **Username:** *Your Koofr Registration Email*
		- **Password:** *The generated Koofr App Password*
- [ ] **4. Verify Connection**
	- Click **Verify Server**.
	- Click **OK** if prompted to let Zotero create or verify the target folder structure.

---

### Phase 3: Configure Mobile Devices (iOS / iPadOS)

- [ ] **1. Open Sync Settings**
	- Open the **Zotero App** on iPad/iPhone.
	- Navigate to **Settings** $\rightarrow$ **Account / Sync Settings** $\rightarrow$ **File Syncing**.
- [ ] **2. Enter WebDAV Credentials**
	- Choose **WebDAV** as the storage provider.
	- Set parameters:
		- **URL:** `https://app.koofr.net/dav/Koofr/`
		- **Username:** *Your Koofr Registration Email*
		- **Password:** *The generated Koofr App Password*
- [ ] **3. Verify**
	- Tap **Verify** to complete the mobile integration.

---

## Verification & Testing

> [!TIP] How to test your setup:
> 1. Add a new PDF attachment to any record in Zotero Desktop.
> 2. Click the **Green Sync Arrow** (top right corner).
> 3. Open your Koofr web dashboard and inspect the `zotero` directory. 
> 4. You should see `.zip` and `.prop` files being uploaded.