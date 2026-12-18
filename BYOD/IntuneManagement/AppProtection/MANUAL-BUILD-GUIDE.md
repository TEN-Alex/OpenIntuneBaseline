# OIB BYOD App Protection (v2.0): how to build the policies by hand

Source: `BYOD/IntuneManagement/AppProtection` (2 JSON files). The JSON is the source of truth, as [`BYOD/README.md`](/BYOD/README.md) says.

| Policy | Graph type | Description (OIBID) |
|---|---|---|
| `iOS - OIB - App Protection - U - BYOD L2+ - v2.0` | `iosManagedAppProtection` | `OIBID:79695F88-44D7-49CA-B06B-6385A3411523` |
| `Android - OIB - App Protection - U - BYOD L2+ - v2.0` | `androidManagedAppProtection` | `OIBID:62651D3B-5693-4ED2-96D0-5259BB33AB66` |

Both policies follow **Level 2 (enterprise enhanced data protection)** of Microsoft's [data protection framework](https://learn.microsoft.com/en-us/intune/app-management/protection/data-protection-framework), with some settings raised to Level 3. [`BYOD/CHANGELOG.md`](/BYOD/CHANGELOG.md) lists every deviation. Setting labels in this guide were checked against Microsoft Learn ([iOS settings](https://learn.microsoft.com/en-us/intune/app-management/protection/ref-settings-ios), [Android settings](https://learn.microsoft.com/en-us/intune/app-management/protection/ref-settings-android)) and against the Graph beta `iosManagedAppProtection` / `androidManagedAppProtection` resources.

## Before you start (prerequisites)

1. **Assignment filters:** create one **Managed apps** filter for **Android** and one for **iOS/iPadOS**, each with this rule:
   ```
   (app.deviceManagementType -eq "Unmanaged")
   ```
   These policies target **all app types**. Without the filter they also apply to managed (corporate) devices.
2. **Entra Conditional Access:** add a policy that requires **Require app protection policy** for iOS and Android, and block legacy authentication.

## Steps that apply to both policies

1. Go to **Intune admin center → Apps → Protection → + Create policy → iOS/iPadOS** (or **Android**).
2. **Basics:** enter the exact **Name** from the table above, and paste the `OIBID:...` value into **Description**.
3. **Apps:**
   - **Target to apps on all device types:** **Yes** (`targetedAppManagementLevels: unspecified`).
   - **Target policy to:** **Microsoft Apps** (older portal label: *All Microsoft Apps*; `appGroupType: allMicrosoftApps`).
   - Don't add apps one by one. Microsoft maintains this list, and Intune fills in the JSON `apps` array automatically (40 iOS apps and 39 Android apps at export time; the iOS list includes an odd `wefwef` bundle ID). Don't add custom apps.
4. Configure **Data protection**, **Access requirements** and **Conditional launch** using the tables below.
5. **Scope tags:** Default.
6. **Assignments:** include your BYOD **user** groups ("U" means user-targeted). Add the matching platform filter in **Include filtered devices in assignment** mode.

> **Greyed-out settings:** both policies set **Receive data from other apps = All apps** (the Level 2 value). With that value, Intune greys out **Open data into Org documents** and **Allow users to open data from selected services** and doesn't enforce them. The JSON still holds values for them (Allow; OneDrive for Business, SharePoint, Camera, Photo Library), but they only matter if you raise *Receive data from other apps* to **Policy managed apps** (Level 3). You don't need to set them.

---

## iOS/iPadOS: iOS - OIB - App Protection - U - BYOD L2+ - v2.0

### Data protection: Data Transfer
| Portal setting | Value | JSON property |
|---|---|---|
| Backup org data to iTunes and iCloud backups | **Block** | `dataBackupBlocked: true` |
| Send org data to other apps | **Policy managed apps with Open-In/Share filtering** | `allowedOutboundDataTransferDestinations: managedApps` + `filterOpenInToOnlyManagedApps: true` (`disableProtectionOfManagedOutboundOpenInData: false`) |
| ↳ Select apps to exempt | Keep the default entry **Default** = `skype;app-settings;calshow;itms;itmss;itms-apps;itms-appss;itms-services;` | `exemptedAppProtocols` |
| ↳ Select universal links to exempt | Keep the defaults (`http/https://maps.apple.com`, `http/https://facetime.apple.com`) | `exemptedUniversalLinks` |
| ↳ Select managed universal links | Keep the defaults (52 entries: OneDrive, Power Apps, Power BI, ServiceNow, SharePoint, Stream, Teams, To Do, Viva Engage/Yammer, Zoom, and more) | `managedUniversalLinks` |
| Save copies of org data | **Block** | `saveAsBlocked: true` |
| ↳ Allow user to save copies to selected services | **OneDrive for Business, SharePoint, Photo Library** | `allowedDataStorageLocations` |
| Transfer telecommunication data to | **Any dialer app** | `dialerRestrictionLevel: allApps` |
| Transfer messaging data to | **Any messaging app** | `protectedMessagingRedirectAppType: anyApp` |
| Receive data from other apps | **All Apps** | `allowedInboundDataTransferSources: allApps` (`protectInboundDataFromUnknownSources: false`, so this is *not* "All apps with incoming Org data") |
| ↳ Open data into Org documents | *(greyed out, see the note above)* | `blockDataIngestionIntoOrganizationDocuments: false` |
| ↳ Allow users to open data from selected services | *(greyed out, see the note above)* | `allowedDataIngestionLocations` |
| Restrict cut, copy, and paste between other apps | **Policy managed apps with paste in** | `allowedOutboundClipboardSharingLevel: managedAppsWithPasteIn` |
| ↳ Cut and copy character limit for any app | `0` | `allowedOutboundClipboardSharingExceptionLength` |
| Third party keyboards | **Allow** | `thirdPartyKeyboardsBlocked: false` |

### Data protection: Encryption
| Portal setting | Value | JSON property |
|---|---|---|
| Encrypt org data | **Require** | `appDataEncryptionType: whenDeviceLocked` |

### Data protection: Functionality
| Portal setting | Value | JSON property |
|---|---|---|
| Sync policy managed app data with native apps or add-ins | **Allow** (this also covers Contacts, Calendar and widgets) | `contactSyncBlocked: false`, `allowWidgetContentSync: true` |
| Printing org data | **Block** *(raised to Level 3)* | `printBlocked: true` |
| Restrict web content transfer with other apps | **Microsoft Edge** | `managedBrowser: microsoftEdge`, `managedBrowserToOpenLinksRequired: true` |
| ↳ Unmanaged browser protocol | *(blank)* | `customBrowserProtocol` |
| Org data notifications | **Block org Data** | `notificationRestriction: blockOrganizationalData` |
| Genmoji | **Allow** | `genmojiConfigurationState: notBlocked` |
| Screen capture | **Allow** | `screenCaptureConfigurationState: notBlocked` |
| Writing Tools | **Allow** | `writingToolsConfigurationState: notBlocked` |

### Access requirements
| Portal setting | Value | JSON property |
|---|---|---|
| PIN for access | **Require** | `pinRequired: true` |
| PIN type | **Numeric** | `pinCharacterSet: numeric` |
| Simple PIN | **Block** *(Level 3)* | `simplePinBlocked: true` |
| Select minimum PIN length | `6` *(Level 3)* | `minimumPinLength` |
| Touch ID instead of PIN for access (iOS 8+) | **Allow** | `fingerprintBlocked: false` |
| ↳ Override Touch ID with PIN after timeout | **Require** | — |
| ↳ Timeout (minutes of inactivity) | `1440` | `pinRequiredInsteadOfBiometricTimeout: P1D` |
| Face ID instead of PIN for access (iOS 11+) | **Allow** | `faceIdBlocked: false` |
| PIN reset after number of days | **No** | `periodBeforePinReset: PT0S` |
| App PIN when device PIN is set | **Enable** (the app PIN is still required) | `disableAppPinIfDevicePinIsSet: false` |
| Work or school account credentials for access | **Not required** | `organizationalCredentialsRequired: false` |
| Recheck the access requirements after (minutes of inactivity) | `30` | `periodOnlineBeforeAccessCheck: PT30M` |

### Conditional launch: App conditions
Add each row from the **Select one** dropdown.

| Setting | Value | Action | JSON |
|---|---|---|---|
| Max PIN attempts | `5` | **Reset PIN** | `maximumPinRetries: 5`, `appActionIfMaximumPinRetriesExceeded: block` |
| Offline grace period | `10080` | **Block access (minutes)** | `periodOfflineBeforeAccessCheck: P7D` |
| Offline grace period | `30` | **Wipe data (days)** | `periodOfflineBeforeWipeIsEnforced: P30D` |
| Disabled account | — | **Block access** | `appActionIfUnableToAuthenticateUser: block` |

### Conditional launch: Device conditions
| Setting | Value | Action | JSON |
|---|---|---|---|
| Jailbroken/rooted devices | — | **Wipe data** *(Level 3)* | `deviceComplianceRequired: true`, `appActionIfDeviceComplianceRequired: wipe` |

Jailbroken/rooted devices is the **only** device condition, so leave the blank **Select one** row empty. If you picked another setting (for example *Min OS version*) by mistake, the wizard shows "The value must not be empty". Remove that row with **… → Delete**.

Don't add any of these. They're all null or `notConfigured` in the JSON:
- App conditions: Min app version, Min SDK version, Non-working time
- Device conditions: Min/Max OS version, Device model(s), Max allowed device threat level

OIB leaves Min OS version out on purpose and maintains it with [IntuneComplianceMaintainer](https://github.com/SkipToTheEndpoint/IntuneComplianceMaintainer). `appActionIfIosDeviceModelNotAllowed: block` and `mobileThreatDefenseRemediationAction: block` are just defaults with no value attached.

---

## Android: Android - OIB - App Protection - U - BYOD L2+ - v2.0

### Data protection: Data Transfer
| Portal setting | Value | JSON property |
|---|---|---|
| Backup org data to Android backup services | **Block** | `dataBackupBlocked: true` |
| Send org data to other apps | **Policy managed apps** | `allowedOutboundDataTransferDestinations: managedApps` |
| ↳ Select apps to exempt | *(none)* | `exemptedAppPackages: []` |
| Save copies of org data | **Block** | `saveAsBlocked: true` |
| ↳ Allow user to save copies to selected services | **OneDrive for Business, SharePoint, Photo Library** | `allowedDataStorageLocations` |
| Transfer telecommunications data to | **Any dialer app** | `dialerRestrictionLevel: allApps` |
| Transfer messaging data to | **Any messaging app** | `protectedMessagingRedirectAppType: anyApp` |
| Receive data from other apps | **All Apps** | `allowedInboundDataTransferSources: allApps` |
| ↳ Open data into Org documents | *(greyed out, see the note above)* | `blockDataIngestionIntoOrganizationDocuments: false` |
| ↳ Allow users to open data from selected services | *(greyed out, see the note above)* | `allowedDataIngestionLocations` |
| Restrict cut, copy, and paste between other apps | **Policy managed apps with paste in** | `allowedOutboundClipboardSharingLevel: managedAppsWithPasteIn` |
| ↳ Cut and copy character limit for any app | `0` | `allowedOutboundClipboardSharingExceptionLength` |
| Screen capture and Google Assistant | **Block** | `screenCaptureBlocked: true` |
| Approved keyboards | **Not required** | `keyboardsRestricted: false` |

### Data protection: Encryption
| Portal setting | Value | JSON property |
|---|---|---|
| Encrypt org data | **Require** | `encryptAppData: true` |
| Encrypt org data on enrolled devices | **Require** | `disableAppEncryptionIfDeviceEncryptionIsEnabled: false` |

### Data protection: Functionality
| Portal setting | Value | JSON property |
|---|---|---|
| Sync policy managed app data with native apps or add-ins | **Allow** | `contactSyncBlocked: false` |
| Printing org data | **Block** *(raised to Level 3)* | `printBlocked: true` |
| Restrict web content transfer with other apps | **Microsoft Edge** | `managedBrowser: microsoftEdge`, `managedBrowserToOpenLinksRequired: true` |
| ↳ Unmanaged Browser ID / Name | *(blank)* | `customBrowserPackageId`, `customBrowserDisplayName` |
| Org data notifications | **Block org Data** | `notificationRestriction: blockOrganizationalData` |

`connectToVpnOnLaunch: false` (Microsoft Tunnel for MAM) isn't used, so leave it alone.

### Access requirements
| Portal setting | Value | JSON property |
|---|---|---|
| PIN for access | **Require** | `pinRequired: true` |
| PIN type | **Numeric** | `pinCharacterSet: numeric` |
| Simple PIN | **Block** *(Level 3)* | `simplePinBlocked: true` |
| Select minimum PIN length | `6` *(Level 3)* | `minimumPinLength` |
| Biometrics instead of PIN for access | **Allow** | `fingerprintAndBiometricEnabled: true`, `biometricAuthenticationBlocked: false` |
| ↳ Override biometric with PIN after timeout | **Require** | — |
| ↳ Timeout (minutes of inactivity) | `1440` | `pinRequiredInsteadOfBiometricTimeout: P1D` |
| ↳ Class 3 biometrics (Android 9.0+) | **Require** *(Level 3)* | `requireClass3Biometrics: true` |
| ↳ Override biometrics with PIN after biometric updates | **Require** *(Level 3)* | `requirePinAfterBiometricChange: true` |
| PIN reset after number of days | **No** | `periodBeforePinReset: PT0S` |
| Select number of previous PIN values to maintain | `0` | `previousPinBlockCount: 0` |
| App PIN when device PIN is set | **Require** | `disableAppPinIfDevicePinIsSet: false` |
| Work or school account credentials for access | **Not required** | `organizationalCredentialsRequired: false` |
| Recheck the access requirements after (minutes of inactivity) | `30` | `periodOnlineBeforeAccessCheck: PT30M` |

### Conditional launch: App conditions
| Setting | Value | Action | JSON |
|---|---|---|---|
| Max PIN attempts | `5` | **Reset PIN** | `maximumPinRetries: 5`, `appActionIfMaximumPinRetriesExceeded: block` |
| Offline grace period | `10080` | **Block access (minutes)** | `periodOfflineBeforeAccessCheck: P7D` |
| Offline grace period | `30` | **Wipe data (days)** | `periodOfflineBeforeWipeIsEnforced: P30D` |
| Disabled account | — | **Block access** | `appActionIfUnableToAuthenticateUser: block` |

### Conditional launch: Device conditions
| Setting | Value | Action | JSON |
|---|---|---|---|
| Jailbroken/rooted devices | — | **Wipe data** *(Level 3)* | `deviceComplianceRequired: true`, `appActionIfDeviceComplianceRequired: wipe` |
| Play integrity verdict | **Basic integrity and device integrity** (shown as "Basic integrity & certified devices" in some views) | **Block access** | `requiredAndroidSafetyNetDeviceAttestationType: basicIntegrityAndDeviceCertification`, `appActionIfAndroidSafetyNetDeviceAttestationFailed: block` |
| Play integrity verdict evaluation type | **Check strong integrity** (older label: *Required SafetyNet evaluation type → Hardware-backed key*) | — | `requiredAndroidSafetyNetEvaluationType: hardwareBacked` |
| Require threat scan on apps | — | **Block access** | `requiredAndroidSafetyNetAppsVerificationType: enabled`, `appActionIfAndroidSafetyNetAppsVerificationFailed: block` |
| Require device lock | **Medium Complexity** | **Block access** | `appActionIfDevicePasscodeComplexityLessThanMedium: block` |
| Samsung Knox device attestation | — | **Block access on supported devices** | `appActionIfSamsungKnoxAttestationRequired: blockWhenSettingIsSupported` |

**Knox action:** the CHANGELOG just says "Block access". The exported value is `blockWhenSettingIsSupported`, which is the portal option **Block access on supported devices**. Pick that one so non-Samsung devices aren't blocked.

**Not configured (leave out):**
- Min app version, Non-working time.
- Min/Max OS version and Min patch version. Level 2 recommends these, but OIB leaves them out on purpose; see [IntuneComplianceMaintainer](https://github.com/SkipToTheEndpoint/IntuneComplianceMaintainer).
- Device manufacturers, Min Company Portal version, Max Company Portal version age.
- Max allowed device threat level and Primary MTD service.

The JSON also has a few leftover default values that aren't part of the UI setup:
- `deviceLockRequired: false` and `appActionIfDeviceLockNotSet: block` are the legacy device-lock flags. *Require device lock* above is what applies.
- `appActionIfAndroidDeviceManufacturerNotAllowed` / `...DeviceModelNotAllowed: block` have no list, and the portal has no Android device-model setting.

---

## Settings not shown in the portal

These properties are in the JSON but have no portal control, or are already covered by a setting above. Leave them at the exported value:

| Property | Value | Notes |
|---|---|---|
| `purviewContentEvaluationRequired` | `notRequired` | Not on the iOS or Android settings pages |
| `exemptedUniversalLinks`, `managedUniversalLinks` (iOS) | Microsoft defaults | Shown pre-filled; not changed by OIB |
| `allowWidgetContentSync` (iOS) | `true` | Follows *Sync policy managed app data with native apps or add-ins* |
| `protectInboundDataFromUnknownSources` (iOS) | `false` | Only `true` for "All apps with incoming Org data" |
| `appActionIfAccountIsClockedOut`, `gracePeriodToBlockAppsDuringOffClockHours` | null | Non-working time isn't configured |
| `*CompanyPortalUpdateDeferralInDays` (Android) | `0` | Max Company Portal version age isn't configured |

## iOS and Android differences

| Area | iOS | Android |
|---|---|---|
| Send org data | Policy managed apps **with Open-In/Share filtering** | Policy managed apps |
| Screen capture | Allowed (Apple Intelligence: Genmoji, Writing Tools, Screen capture all Allow) | **Blocked** (Screen capture and Google Assistant) |
| Biometrics | Touch ID / Face ID allowed | Biometrics allowed, **Class 3 required**, PIN after biometric change |
| Device conditions | Jailbroken → Wipe data | Rooted → Wipe data; Play Integrity (strong) → Block; threat scan → Block; device lock Medium → Block; Knox → Block on supported devices |

## Checking your work and alternatives
- When you're done, compare the policy with the JSON. Ignore [`SETTINGSOUTPUT.md`](/BYOD/SETTINGSOUTPUT.md) for this: it leaves out Photo Library and the Android device conditions.
- Alternatives to building by hand:
  - Import the JSON with **IntuneManagement** (Micke-K).
  - POST it to `https://graph.microsoft.com/beta/deviceAppManagement/iosManagedAppProtections` (or `androidManagedAppProtections`), then call `/{id}/targetApps` with `appGroupType: allMicrosoftApps`.
