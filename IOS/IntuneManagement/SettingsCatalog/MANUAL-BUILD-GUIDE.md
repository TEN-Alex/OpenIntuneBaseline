# OIB iOS v1.0-beta: how to build the Settings Catalog policies by hand

Source: `TEN-Alex/OpenIntuneBaseline` @ `ios-v1.0-beta` / `IOS/IntuneManagement/SettingsCatalog` (8 JSON files)

## Steps that apply to every policy

1. Go to **Intune admin center → Devices → iOS/iPadOS → Configuration → + Create → New Policy**.
2. Set **Profile type** to **Settings catalog**, then click **Create**.
3. **Basics:** set **Name** to the exact policy name shown below. The JSON files have an empty **Description**.
4. **Configuration settings:** click **+ Add settings**, search for each setting by the name given below (or its Setting ID), tick it, close the picker, and set the value.
5. **Scope tags:** use Default (`0`), which is what the JSON has.
6. **Assignments:** the exports contain **no assignments**, so assign each policy to your own device groups. The "D" in the names means these are device-targeted policies.
7. Most `Restrictions` settings only apply to **supervised** (ADE/Apple Business Manager) devices. The info (ⓘ) icon on each setting shows its supervision and OS requirements.

> In the JSON, a choice value such as `..._allowappinstallation_false` means set the toggle to **False**, and `..._true` means **True**.

---

## 1. iOS - OIB - SC - Authentication - D - Enterprise SSO - v1.0

**Category:** Authentication → **Extensible Single Sign On (SSO)**. This sets up the Microsoft Enterprise SSO plug-in (Authenticator).

| Setting | Value |
|---|---|
| Extension Identifier | `com.microsoft.azureauthenticator.ssoextension` |
| Type | **Redirect** (stored as `extensiblesso_type_1`) |
| URLs (add 7 entries) | `https://login.microsoftonline.com`<br>`https://login.microsoft.com`<br>`https://sts.windows.net`<br>`https://login.partner.microsoftonline.cn`<br>`https://login.chinacloudapi.cn`<br>`https://login.microsoftonline.us`<br>`https://login-us.microsoftonline.com` |
| Extension Data | Add the 6 entries below |

**Extension Data entries.** For each one, click **+ Add**, enter the Key, pick the Type, and enter the Value:

| # | Key | Type | Value |
|---|---|---|---|
| 1 | `appprefixallowlist` | String | `com.microsoft.,com.apple.` |
| 2 | `browser_sso_interaction_enabled` | Integer | `1` |
| 3 | `disable_explicit_app_prompt_and_autologin` | Integer | `1` |
| 4 | `enable_sso_on_all_managedapps` | Integer | `1` |
| 5 | `appblocklist` | String | `com.apple.mobilesafari, com.apple.SafariViewService` |
| 6 | `device_registration` | String | `{{DEVICEREGISTRATION}}` |

What it does: SSO is enabled for all managed apps and for apps whose bundle IDs start with `com.microsoft.` or `com.apple.`. Safari and SafariViewService are excluded. Browser SSO interaction is turned on, explicit app prompts are suppressed, and `{{DEVICEREGISTRATION}}` is the Intune token that lets users register the device in Entra ID through the plug-in. Microsoft Authenticator must be deployed to the devices.

---

## 2. iOS - OIB - SC - Device Security - D - App Store - v1.0

**Category:** Restrictions

| Setting | Setting ID | Value |
|---|---|---|
| Allow App Installation | `allowappinstallation` | **False** |
| Allow App Removal | `allowappremoval` | **False** |

What it does: hides the App Store and blocks app install and removal by users. Apps are delivered only through Intune or VPP. This requires supervision.

---

## 3. iOS - OIB - SC - Device Security - D - Apple Intelligence - v1.0

**Category:** Restrictions

| Setting | Value |
|---|---|
| Allow External Intelligence Integrations | **False** (blocks ChatGPT and other third-party AI integrations) |
| Allow Mail Summary | **False** |
| Allow Notes Transcription Summary | **False** |
| Allow Writing Tools | **False** |

---

## 4. iOS - OIB - SC - Device Security - D - Cloud and Storage - v1.0

**Category:** Restrictions

| Setting | Value |
|---|---|
| Allow Cloud Backup | **False** |
| Allow Cloud Document Sync | **False** |
| Allow Cloud Keychain Sync | **False** |
| Allow Cloud Photo Library | **False** |
| Allow Cloud Private Relay | **False** |
| Allow Enterprise Book Backup | **False** |
| Allow Managed Apps Cloud Sync | **False** |
| Force Encrypted Backup | **True** |

What it does: blocks iCloud backup and sync of documents, keychain, photos, managed-app data and enterprise books, and turns off iCloud Private Relay. Local (Finder/iTunes) backups must be encrypted.

---

## 5. iOS - OIB - SC - Device Security - D - Lock Screen - v1.0

**Category:** Restrictions

| Setting | Value |
|---|---|
| Allow Lock Screen Control Center | **False** |
| Allow Lock Screen Notifications View | **False** |
| Allow Lock Screen Today View | **False** |

> The first two settings are also in the Security Hardening policy below, with the same values. Identical values do not cause an Intune conflict. If you change one in either policy, change it in both, or that setting will report a conflict.

---

## 6. iOS - OIB - SC - Device Security - D - Password - v1.0

**Category:** Passcode

| Setting | Value |
|---|---|
| Require Passcode on Device (`requirepasscode`) | **True** |
| Require Complex Passcode (`requirecomplexpasscode`) | **True** |
| Minimum Passcode Length | `6` |
| Maximum Number of Failed Attempts | `10` (the device is erased after 10 failed attempts) |
| Maximum Inactivity In Minutes (auto-lock) | `2` |
| Maximum Grace Period In Minutes | `0` (a passcode is required immediately on unlock) |

---

## 7. iOS - OIB - SC - Device Security - D - Security Hardening - v1.0

This policy has **2 top-level settings**, so you add settings from two categories.

### a) MDM Options
| Setting | Value |
|---|---|
| Activation Lock Allowed While Supervised | **True** |

### b) Restrictions
| Setting | Value |
|---|---|
| Allow Account Modification | **False** |
| Allow AirPrint iBeacon Discovery | **False** |
| Allow App Cellular Data Modification | **False** |
| Allow Apple Personalized Advertising | **False** |
| Allow Auto Unlock | **False** |
| Allow Device Name Modification | **False** |
| Allow Diagnostic Submission | **False** |
| Allow Enterprise App Trust | **False** |
| Allow Erase Content And Settings | **False** |
| Allow Files Network Drive Access | **False** |
| Allow Files USB Drive Access | **False** |
| Allow Lock Screen Control Center | **False** *(also in Lock Screen)* |
| Allow Lock Screen Notifications View | **False** *(also in Lock Screen)* |
| Allow Open From Managed To Unmanaged | **False** |
| Allow UI Configuration Profile Installation | **True** |
| Allow Untrusted TLS Prompt | **False** |
| Allow USB Restricted Mode | **True** (keeps USB Restricted Mode on while the device is locked) |
| Allow VPN Creation | **False** |
| Force AirDrop Unmanaged | **True** (AirDrop is treated as an unmanaged destination) |
| Force AirPlay Outgoing Requests Pairing Password | **True** |
| Force Authentication Before AutoFill | **True** |
| Force Automatic Date And Time | **True** |
| Force Limit Ad Tracking | **True** |

Notes:
- **Allow Erase Content And Settings = False** stops users from wiping the device themselves. Only Intune can wipe it.
- **Activation Lock Allowed While Supervised = True** lets users turn on Activation Lock. You can still bypass it from Intune because the device is supervised.

---

## 8. iOS - OIB - SC - Updates - D - Update Configuration - v1.0

This policy has **2 top-level settings**, both declarative (DDM). Add them from **Declarative Device Management (DDM)**.

### a) DDM → Software Update (enforce latest version)
| Setting | Value |
|---|---|
| Enforce Latest Software Update Version | Pick the option that shows **Delay In Days** and **Install Time** under it (stored as option index `_0`). |
| ↳ Delay In Days | `3` |
| ↳ Install Time | `10:00` (device local time, HH:mm) |

What it does: when Apple releases a new iOS version, the device is forced onto it 3 days later at 10:00.

### b) DDM → Software Update Settings
| Setting | Value |
|---|---|
| Automatic Actions → Download | **Always On** (stored as `_1`) |
| Automatic Actions → Install OS Updates | **Always On** (stored as `_1`) |
| Automatic Actions → Install Security Update | **Always On** (stored as `_1`) |
| Notifications | **True** |
| Rapid Security Response → Enable | **True** |

> Apple's schema orders these choices as Allowed / AlwaysOn / AlwaysOff, so `_1` is **Always On**. Before you save, check that the dropdown shows "Always On".

---

## Checking your work

- After you save, the **settingCount** in Graph should match the JSON: 1 for each policy except Security Hardening and Update Configuration, which should be 2. Each category you add counts as one top-level setting.
- Instead of building by hand, you can import the JSON files directly with the **IntuneManagement** tool (Micke-K), which these exports came from. You can also POST the `settings` array to `https://graph.microsoft.com/beta/deviceManagement/configurationPolicies` with `name`, `platforms: "iOS"` and `technologies: "mdm,appleRemoteManagement"`.
