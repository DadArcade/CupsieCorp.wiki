# Cupsie User & Administrator Guide

Welcome to **Cupsie**! Cupsie brings native CUPS print server queues and standalone IPP/IPPS network printers directly into your Chrome browser's print dialog.

This guide details enterprise domain administration as well as manual user configuration.

---

## Quick Overview

1. **Enterprise Deployment**: Domain administrators can force-install Cupsie silently and push pre-configured print servers across the organization. See **[enterprise.md](enterprise.md)**.
2. **User Additions**: End users can manually add personal CUPS servers or local IPP printers on top of enterprise-managed settings.
3. **Printing**: All managed and manually added printers appear directly in Chrome's native print dialog (`Ctrl + P` / `Cmd + P`).

---

## Table of Contents
1. [Domain Admin Setup & Enterprise Deployment](#1-domain-admin-setup--enterprise-deployment)
2. [Manual Installation & Setup](#2-manual-installation--setup)
3. [Adding Personal Printers & CUPS Servers](#3-adding-personal-printers--cups-servers)
4. [Granting Chrome Permissions](#4-granting-chrome-permissions)
5. [Printing with Cupsie](#5-printing-with-cupsie)
6. [Authentication & Saved Passwords](#6-authentication--saved-passwords)
7. [Troubleshooting & IT Support](#7-troubleshooting--it-support)

---

## 1. Domain Admin Setup & Enterprise Deployment

Domain Administrators can centrally manage and push Cupsie across all Chrome devices in an organization.

### Enterprise Deployment Highlights
* **Zero-Touch Installation**: Force-install the extension silently via Google Admin Console or local policy.
* **Pre-Configured Printers**: Push default CUPS print servers and standalone IPP printer lists so printers are immediately available to users.
* **Automatic Identity Matching**: Map printing requests to active user profiles using `${user_name}` placeholders.
* **Policy Protection**: Domain-pushed settings are marked **(Managed by Policy)** in the Options menu and cannot be modified or deleted by end users.

> [!IMPORTANT]
> For complete policy schemas, Google Admin Console instructions, and JSON configuration files for Linux/Windows, refer to the **[Enterprise Deployment & Policy Guide (enterprise.md)](enterprise.md)**.

---

## 2. Manual Installation & Setup

If Cupsie is not force-installed by your Domain Administrator, users can install the extension manually:

1. Open the [Cupsie Chrome Web Store Page](https://chromewebstore.google.com/detail/cupsie-corp/blocbkaedafljnkkmhmlhnlpokoajdjg).
2. Click **Add to Chrome** and confirm the prompt.
3. The Cupsie icon will appear in your Chrome toolbar.
4. Domain policy will apply to the extension automatically.

---

## 3. Adding Personal Printers & CUPS Servers

Users can manually add personal or home network printers. These settings coexist alongside any enterprise-managed printers pushed by your Domain Administrator.

### Opening Extension Options
* Click the **Cupsie icon** in your toolbar and select **Options** (or right-click the icon $\rightarrow$ **Options**).

<img width="60%" alt="cupsie-options" src="https://github.com/user-attachments/assets/87864635-4732-418c-a9d9-c052735b0c46" />

### Adding Personal CUPS Print Servers
To add custom print servers not pre-configured by your administrator:
1. Open the **Options** page and locate **CUPS Servers**.
2. Enter your server URLs or IP addresses (one per line):
   ```text
   http://192.168.1.10:631
   https://cups-server.local
   ```
3. Cupsie automatically discovers print queues on those servers.

> [!NOTE]
> Managed servers configured by your Domain Admin are marked as **(Managed by Policy)** and cannot be removed here.

### Adding Personal Standalone IPP/IPPS Printers
To connect directly to a network printer:
1. Locate **Standalone IPP Printers** on the Options page.
2. Enter the details:
   * **URL**: E.g., `ipp://192.168.1.50:631/ipp/print` or `http://10.0.1.25/ipp/print`
   * **Name** *(Optional)*: Friendly nickname (e.g., `Home Color Laser`).
3. Click **+ Add Another Printer** to add more printers.

<details>
<summary>🔑 <b>Advanced Settings: Requesting Username & Sync Intervals</b></summary>

* **Default Requesting Username**: Tells print servers who you are (defaults to "Chrome User" unless set by Domain Policy).
* **Background Sync Interval**: Set how frequently (in minutes) Cupsie refreshes printer status in the background.
</details>

---

## 4. Granting Chrome Permissions

For manually added printers, Chrome requires explicit permission to access devices on your network:

1. Click the blue **Save Settings** button at the bottom of the Options page.
2. **Approve Permission Prompt**: Chrome displays a browser popup requesting host permissions.
   > [!IMPORTANT]
   > Click **Allow** or **Grant**. If denied, Chrome blocks Cupsie from reaching manually added network printers. Domain-managed force-installs auto-grant permissions.
3. Upon approval, a green banner confirms: **"Settings saved and printers synced!"**

<img width="458" height="279" alt="cupsie-permissions" src="https://github.com/user-attachments/assets/a9630987-bf0e-4cd0-8f6b-f0f4d2f2dfb5" />

> [!TIP]
> **Chrome Sync**: Manually added printers sync across your signed-in Chrome browsers. Local network permissions must be confirmed once per device by clicking **Save Settings**.

---

## 5. Printing with Cupsie

1. Open Chrome's print dialog using `Ctrl + P` (Windows/Linux) or `Cmd + P` (macOS).
2. In the **Destination** dropdown, select your printer. Both Domain-Managed and manually added printers appear here.
3. Custom printer settings (paper trays, duplexing, quality) can be adjusted under printer options.
4. Click **Print**!

---

## 6. Authentication & Saved Passwords

If a domain printer or personal printer requires authentication, a **Printer Login Required** window will pop up automatically when printing.

### Logging In
1. Enter your **Username** and **Password** in the prompt.
2. Click **Save Credentials**. Cupsie verifies them immediately:
   * ✅ **Green message**: Credentials verified; dialog closes automatically.
   * ❌ **Red message**: Invalid login; check credentials and retry.
3. Check **"Don't ask again"** to save credentials for that printer.

### Managing Stored Logins
* View saved logins under **Stored Credentials** on the Options page.
* Click the **✕** button next to an entry to delete credentials, then click **Save Settings**.

---

## 7. Troubleshooting & IT Support

| Issue | Cause | Action |
| :--- | :--- | :--- |
| **Printers missing in print dialog** | Unreachable server or missing permissions | Verify network connectivity. For manual printers, click **Save Settings** in Options and grant permissions. |
| **HTTP 401 / 403 Unauthorized** | Authentication required | Enter valid user credentials in the login prompt. |
| **Network Connection Failed** | Printer offline or wrong subnet | Ensure printer is powered on and connected to the corporate/local network. |
| **Proxy / Firewall Block (HTTP 407)** | Intercepting proxy or network block | Contact your Domain Administrator to verify proxy rules. |

### Diagnostic Logs for IT Administrators
1. Open the Options page and click **View Troubleshooting Logs →**.
2. Click **Download Log** to export a diagnostic `.txt` log file. Send this file to your IT / Domain Administrator for fast troubleshooting.

