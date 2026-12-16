# OIB BYOD App Protection (v2.0): how to build the policies by hand

Source: `BYOD/IntuneManagement/AppProtection` (2 JSON files)

| File | Graph type | Description (OIBID) |
|---|---|---|
| `iOS - OIB - App Protection - U - BYOD L2+ - v2.0` | `iosManagedAppProtection` | `OIBID:79695F88-44D7-49CA-B06B-6385A3411523` |
| `Android - OIB - App Protection - U - BYOD L2+ - v2.0` | `androidManagedAppProtection` | `OIBID:62651D3B-5693-4ED2-96D0-5259BB33AB66` |

Both are **L2+ (enterprise enhanced data protection)**, **user-targeted ("U")** app protection policies for unenrolled or BYOD devices. The JSON has **no assignments**, so assign each policy to your own user groups.

## Steps that apply to both policies

1. Go to **Intune admin center → Apps → Protection → + Create policy → iOS/iPadOS** (or **Android**).
2. **Basics:** set **Name** to the exact display name, and paste the `OIBID:...` value into **Description**. OIB uses the OIBID to track versions.
3. **Apps:**
   - **Target to apps on all device types:** **Yes** (`targetedAppManagementLevels = unspecified`).
   - **Target policy to:** **All Microsoft Apps** (`appGroupType = allMicrosoftApps`).
   - Don't add individual apps. Intune fills in the `apps` array in the JSON automatically from its own Microsoft-app list (39 Android apps, 40 iOS apps at export time). The iOS list includes a bundle ID `wefwef`, which comes from that generated list. You don't need to add it.
4. Fill in **Data protection**, **Access requirements** and **Conditional launch** using the tables below.
5. **Scope tags:** Default. **Assignments:** your BYOD user groups.

---

## iOS/iPadOS: iOS - OIB - App Protection - U - BYOD L2+ - v2.0

### Data protection: data transfer
| Portal setting | Value | JSON property |
|---|---|---|
| Backup org data to iTunes and iCloud backups | **Block** | `dataBackupBlocked: true` |
| Send org data to other apps | **Policy managed apps with Open-In/Share filtering** | `allowedOutboundDataTransferDestinations: managedApps` + `filterOpenInToOnlyManagedApps: true` |
| ↳ Select apps to exempt | Leave the default: `skype;app-settings;calshow;itms;itmss;itms-apps;itms-appss;itms-services;` | `exemptedAppProtocols` |
| ↳ Select universal links to exempt / managed universal links | Leave the defaults (Apple FaceTime/Maps exempt; 52 Microsoft and partner managed links). These aren't edited in this baseline. | `exemptedUniversalLinks`, `managedUniversalLinks` |
| Save copies of org data | **Block** | `saveAsBlocked: true` |
| ↳ Allow user to save copies to selected services | **OneDrive for Business, SharePoint, Photo Library** | `allowedDataStorageLocations` |
| Transfer telecommunication data to | **Any phone app** | `dialerRestrictionLevel: allApps` |
| Transfer messaging data to | **Any messaging app** | `protectedMessagingRedirectAppType: anyApp` |
| Receive data from other apps | **All apps** | `allowedInboundDataTransferSources: allApps` |
| ↳ Open data into Org documents | **Allow** | `blockDataIngestionIntoOrganizationDocuments: false` |
| ↳ Allow users to open data from selected services | **OneDrive for Business, SharePoint, Camera, Photo Library** | `allowedDataIngestionLocations` |
| Restrict cut, copy, and paste between other apps | **Policy managed apps with paste in** | `allowedOutboundClipboardSharingLevel: managedAppsWithPasteIn` |
| ↳ Cut and copy character limit for any app | `0` | `allowedOutboundClipboardSharingExceptionLength` |
| Third party keyboards | **Allow** | `thirdPartyKeyboardsBlocked: false` |

### Data protection: encryption and functionality
| Portal setting | Value | JSON property |
|---|---|---|
| Encrypt org data | **Require** (when device is locked) | `appDataEncryptionType: whenDeviceLocked` |
| Sync policy managed app data with native apps or add-ins | **Allow** | `contactSyncBlocked: false` |
| Printing org data | **Block** | `printBlocked: true` |
| Restrict web content transfer with other apps | **Microsoft Edge** | `managedBrowser: microsoftEdge`, `managedBrowserToOpenLinksRequired: true` |
| Unmanaged browser protocol | *(blank)* | `customBrowserProtocol` |
| Org data notifications | **Block org Data** | `notificationRestriction: blockOrganizationalData` |
| Start Microsoft Tunnel connection on app-launch | Not configured / No | — |
| Genmoji | **Allow** | `genmojiConfigurationState: notBlocked` |
| Screen capture | **Allow** | `screenCaptureConfigurationState: notBlocked` |
| Writing Tools | **Allow** | `writingToolsConfigurationState: notBlocked` |
| Protect inbound data from unknown sources *(if shown)* | No | `protectInboundDataFromUnknownSources: false` |
| Allow widget content sync *(if shown)* | Allow | `allowWidgetContentSync: true` |

### Access requirements
| Portal setting | Value | JSON property |
|---|---|---|
| PIN for access | **Require** | `pinRequired: true` |
| PIN type | **Numeric** | `pinCharacterSet: numeric` |
| Simple PIN | **Block** | `simplePinBlocked: true` |
| Select minimum PIN length | `6` | `minimumPinLength` |
| Touch ID instead of PIN for access | **Allow** | `fingerprintBlocked: false` |
| Override biometrics with PIN after timeout | **Require** | (enabled by the timeout below) |
| ↳ Timeout (minutes of inactivity) | `1440` (1 day) | `pinRequiredInsteadOfBiometricTimeout: P1D` |
| Face ID instead of PIN for access | **Allow** | `faceIdBlocked: false` |
| PIN reset after number of days | **No** | `periodBeforePinReset: PT0S` |
| Number of previous PIN values to maintain | `0` | `previousPinBlockCount` |
| App PIN when device PIN is set | **Require** | `disableAppPinIfDevicePinIsSet: false` |
| Work or school account credentials for access | **Not required** | `organizationalCredentialsRequired: false` |
| Recheck the access requirements after (minutes of inactivity) | `30` | `periodOnlineBeforeAccessCheck: PT30M` |

### Conditional launch
| Condition | Value | Action | JSON |
|---|---|---|---|
| Max PIN attempts | `5` | **Reset PIN** | `maximumPinRetries: 5`, `appActionIfMaximumPinRetriesExceeded: block` |
| Offline grace period | `10080` minutes (7 days) | **Block access** | `periodOfflineBeforeAccessCheck: P7D` |
| Offline grace period | `30` days | **Wipe data** | `periodOfflineBeforeWipeIsEnforced: P30D` |
| Jailbroken/rooted devices | — | **Wipe data** | `deviceComplianceRequired: true`, `appActionIfDeviceComplianceRequired: wipe` |
| Disabled account | — | **Block access** | `appActionIfUnableToAuthenticateUser: block` |

These are **not configured**: min/max OS version, min app version, min SDK version, device models, and max allowed device threat level (`notConfigured`). Leave them out. The JSON has `appActionIfIosDeviceModelNotAllowed: block` with no model list, which is just a default and has no effect.

---

## Android: Android - OIB - App Protection - U - BYOD L2+ - v2.0

### Data protection: data transfer
| Portal setting | Value | JSON property |
|---|---|---|
| Backup org data to Android backup services | **Block** | `dataBackupBlocked: true` |
| Send org data to other apps | **Policy managed apps** | `allowedOutboundDataTransferDestinations: managedApps` |
| ↳ Select apps to exempt | *(none)* | `exemptedAppPackages: []` |
| Save copies of org data | **Block** | `saveAsBlocked: true` |
| ↳ Allow user to save copies to selected services | **OneDrive for Business, SharePoint, Photo Library** | `allowedDataStorageLocations` |
| Transfer telecommunication data to | **Any dialer app** | `dialerRestrictionLevel: allApps` |
| Transfer messaging data to | **Any messaging app** | `protectedMessagingRedirectAppType: anyApp` |
| Receive data from other apps | **All apps** | `allowedInboundDataTransferSources: allApps` |
| ↳ Open data into Org documents | **Allow** | `blockDataIngestionIntoOrganizationDocuments: false` |
| ↳ Allow users to open data from selected services | **OneDrive for Business, SharePoint, Camera, Photo Library** | `allowedDataIngestionLocations` |
| Restrict cut, copy, and paste between other apps | **Policy managed apps with paste in** | `allowedOutboundClipboardSharingLevel: managedAppsWithPasteIn` |
| ↳ Cut and copy character limit for any app | `0` | `allowedOutboundClipboardSharingExceptionLength` |
| Screen capture and Google Assistant | **Block** | `screenCaptureBlocked: true` |
| Approved keyboards | **Not required** | `keyboardsRestricted: false` |

### Data protection: encryption and functionality
| Portal setting | Value | JSON property |
|---|---|---|
| Encrypt org data | **Require** | `encryptAppData: true` |
| Encrypt org data on enrolled devices | **Require** | `disableAppEncryptionIfDeviceEncryptionIsEnabled: false` |
| Sync policy managed app data with native apps or add-ins | **Allow** | `contactSyncBlocked: false` |
| Printing org data | **Block** | `printBlocked: true` |
| Restrict web content transfer with other apps | **Microsoft Edge** | `managedBrowser: microsoftEdge`, `managedBrowserToOpenLinksRequired: true` |
| Org data notifications | **Block org Data** | `notificationRestriction: blockOrganizationalData` |
| Start Microsoft Tunnel connection on app-launch | **No** | `connectToVpnOnLaunch: false` |

### Access requirements
| Portal setting | Value | JSON property |
|---|---|---|
| PIN for access | **Require** | `pinRequired: true` |
| PIN type | **Numeric** | `pinCharacterSet: numeric` |
| Simple PIN | **Block** | `simplePinBlocked: true` |
| Select minimum PIN length | `6` | `minimumPinLength` |
| Biometrics instead of PIN for access | **Allow** | `fingerprintAndBiometricEnabled: true`, `biometricAuthenticationBlocked: false` |
| ↳ Override biometrics with PIN after timeout | **Require**, timeout `1440` minutes | `pinRequiredInsteadOfBiometricTimeout: P1D` |
| ↳ Class 3 Biometrics (Android 9.0+) | **Require** | `requireClass3Biometrics: true` |
| ↳ Override Biometrics with PIN after biometric updates | **Require** | `requirePinAfterBiometricChange: true` |
| PIN reset after number of days | **No** | `periodBeforePinReset: PT0S` |
| Number of previous PIN values to maintain | `0` | `previousPinBlockCount` |
| App PIN when device PIN is set | **Require** | `disableAppPinIfDevicePinIsSet: false` |
| Work or school account credentials for access | **Not required** | `organizationalCredentialsRequired: false` |
| Recheck the access requirements after (minutes of inactivity) | `30` | `periodOnlineBeforeAccessCheck: PT30M` |

### Conditional launch: app conditions
| Condition | Value | Action | JSON |
|---|---|---|---|
| Max PIN attempts | `5` | **Reset PIN** | `maximumPinRetries: 5`, `appActionIfMaximumPinRetriesExceeded: block` |
| Offline grace period | `10080` minutes (7 days) | **Block access** | `periodOfflineBeforeAccessCheck: P7D` |
| Offline grace period | `30` days | **Wipe data** | `periodOfflineBeforeWipeIsEnforced: P30D` |
| Disabled account | — | **Block access** | `appActionIfUnableToAuthenticateUser: block` |

### Conditional launch: device conditions
| Condition | Value | Action | JSON |
|---|---|---|---|
| Jailbroken/rooted devices | — | **Wipe data** | `deviceComplianceRequired: true`, `appActionIfDeviceComplianceRequired: wipe` |
| Play integrity verdict | **Basic integrity & certified devices** | **Block access** | `requiredAndroidSafetyNetDeviceAttestationType: basicIntegrityAndDeviceCertification`, `appActionIfAndroidSafetyNetDeviceAttestationFailed: block` |
| ↳ Evaluation type | **Hardware-backed key** (check strong integrity) | — | `requiredAndroidSafetyNetEvaluationType: hardwareBacked` |
| Require threat scan on apps | — | **Block access** | `requiredAndroidSafetyNetAppsVerificationType: enabled`, `appActionIfAndroidSafetyNetAppsVerificationFailed: block` |
| Require device lock | **Medium** complexity | **Block access** | `appActionIfDevicePasscodeComplexityLessThanMedium: block` |
| Samsung Knox device attestation | — | **Block access on supported devices** | `appActionIfSamsungKnoxAttestationRequired: blockWhenSettingIsSupported` |

These are **not configured**: min/max OS version, min patch version, min app version, min Company Portal version, Company Portal update deferral (all `0`/null), device manufacturers and models (`block` actions are present but with no list, so they have no effect), and max allowed device threat level (`notConfigured`). The JSON's `deviceLockRequired: false` is the legacy flag. The "Require device lock" condition above is what's actually enforced.

---

## iOS and Android differences

| Area | iOS | Android |
|---|---|---|
| Send org data | Managed apps **with Open-In/Share filtering** | Policy managed apps |
| Screen capture | Allowed | **Blocked** (also blocks Google Assistant) |
| Device health | Jailbreak → wipe | Root → wipe, **Play Integrity (strong) → block**, **app threat scan → block**, **device lock medium → block**, **Knox attestation → block** |
| Biometrics | Touch ID / Face ID allowed | Class 3 biometrics required; PIN required after biometric change |
| Apple Intelligence | Genmoji, Writing Tools and screen capture allowed | n/a |

## Checking your work and alternatives
- You can import the JSON files directly with the **IntuneManagement** tool (Micke-K). You can also POST them to `https://graph.microsoft.com/beta/deviceAppManagement/iosManagedAppProtections` (or `androidManagedAppProtections`), then POST the targeted apps to `/{id}/targetApps` with `appGroupType: allMicrosoftApps`.
- Pair these policies with an Entra Conditional Access policy that requires **"Require app protection policy"**. Without it, users can get around the policy by using unmanaged apps.
