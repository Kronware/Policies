# Data Safety — Vidlr

This page supports the Google Play Data Safety declaration for the Vidlr app.

Builds can select Start.io or Unity LevelPlay with ironSource Ads; older active
releases use Google AdMob. Disclosures must cover all active releases, not just
the latest Internal testing build. Before distributing a LevelPlay build, verify
the final SDK/network configuration against Unity's disclosure guidance and
update the Play Console declaration; this document does not submit it.

---

## Data collected and shared

| Data type | Collected | Shared with third parties | Purpose |
|---|---|---|---|
| App settings (download path, resolution preference, home URL, tab persistence) | Stored on-device only | No | App functionality |
| Browser cookies and cache | Stored on-device only | No | Web browsing session; clearable by user |
| Clipboard URL (read once, immediately cleared) | Read transiently, not stored | No | Offer to open copied URLs in browser |
| Downloaded video files | Saved to device storage chosen by you | Streamed over the local network to your selected receiver when you cast | App functionality |
| Cast receiver details, such as name and local network address | Used for discovery and connecting to your chosen receiver | Google Cast discovery and session control use Google Play services | App functionality |
| Cast video title and playback information | Used to start and control playback | May be sent to the selected receiver during casting | App functionality |
| Approximate location/IP address (LevelPlay/ironSource, free version only) | May be collected | Yes - to Unity/ironSource and advertising partners | Advertising, measurement, fraud prevention |
| Device or other identifiers (LevelPlay/ironSource, where available) | May be collected | Yes - to Unity/ironSource and advertising partners | Advertising, measurement, fraud prevention |
| App interactions (LevelPlay/ironSource ad views/clicks) | May be collected | Yes - to Unity/ironSource and advertising partners | Advertising, measurement |
| Diagnostics (LevelPlay/ironSource technical logs) | May be collected | According to Unity's policy and SDK configuration | Service reliability, analytics, fraud prevention |
| Approximate location/IP address (Start.io, free version only) | Yes | Yes - to Start.io and advertising partners | Advertising, measurement, fraud prevention |
| Device or other identifiers (Start.io advertising ID, where available) | Yes | Yes - to Start.io and advertising/measurement partners | Advertising, measurement, fraud prevention |
| App interactions (Start.io ad views/clicks, free version only) | Yes | Yes - to Start.io and advertising/measurement partners | Advertising, measurement |
| Installed apps (Start.io queries, where available and permitted) | May be collected | May be used in shared advertising profiles | Advertising |
| Diagnostics and crash logs (Start.io SDK) | Yes | Not shared onward according to Start.io's SDK disclosure | SDK analytics and reliability |
| Approximate location (derived from network signals via AdMob, free version only) | May be collected by Google Mobile Ads SDK | Yes — to Google and ad partners | Advertising, analytics |
| App interactions (ad views/clicks/session interaction via AdMob, free version only) | Yes — by Google Mobile Ads SDK | Yes — to Google and ad partners | Advertising, analytics |
| Diagnostics (app/SDK performance via AdMob, free version only) | Yes — by Google Mobile Ads SDK | Yes — to Google and ad partners | Analytics, fraud prevention |
| Device and account identifiers (via AdMob, free version only) | Yes — by Google Mobile Ads SDK | Yes — to Google and ad partners | Advertising, analytics, fraud prevention |
| Personal info (email address / phone number, if associated with account identifiers used by Google ads systems) | May be processed by Google Mobile Ads SDK | Yes — by Google and ad partners | Advertising, analytics, fraud prevention |

---

## Data handling summary

- **The app itself does not request account sign-in or directly collect profile fields** such as name, email, or phone number
- **Settings and session data are local only** — stored on-device, never uploaded to any server
- **Browser data** (cookies, cache, web storage) is stored locally and can be fully cleared from Settings at any time
- **Clipboard** is read only when the app gains focus and a URL is present; the content is cleared immediately and never stored or transmitted
- **Downloaded files** are saved directly to the folder you choose. When you start casting, the selected receiver streams the file directly from your device using HTTP on the local network. Vidlr does not upload the file to Kronware servers.
- **Advertising** is shown only in the free version. Current builds use Start.io with its built-in disclosure/consent feature enabled. See [Start.io's Privacy Policy](https://www.start.io/policy/privacy-policy/) and [Android SDK data disclosure](https://support.start.io/hc/en-us/articles/4413793394962-Google-Play-Safety-Section-Data-Disclosure). No precise-location or Bluetooth permissions are requested for advertising. Test-ad mode does not imply zero SDK data collection. Pro users see no ads.
- **Older releases** use Google AdMob (Google Mobile Ads SDK), subject to [Google's Privacy Policy](https://policies.google.com/privacy). Keep the Google-specific categories below while those releases remain active.
- **LevelPlay builds** initialize Unity LevelPlay/ironSource instead of Start.io and show non-personalized ads until free users allow personalization in a one-time dialog. The choice is saved locally and passed through LevelPlay's GDPR consent API; **Settings > Privacy choices** lets users change it. Declining does not remove ads or guarantee zero SDK data processing. See [Unity's Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy). This manual consent flow is not a certified CMP; review additional regional requirements before a broad rollout. Start.io's built-in disclosure does not cover LevelPlay. Test-device settings are separate from consent and do not imply zero data collection.

### Google Mobile Ads SDK categories for older active releases

When ads are enabled (free version), the app's Play Data safety declaration includes data categories that may be collected/shared by Google Mobile Ads SDK:

- Personal info: Email address, Phone number (when associated with account-linked identifiers in Google ads systems)
- Location: Approximate location
- Identifiers: Device or other identifiers
- App activity: App interactions
- App info and performance: Diagnostics

---

## Permissions used

| Permission | Why it is needed |
|---|---|
| `INTERNET` | Loading web pages, detecting video streams, loading ads, and streaming selected downloads to cast receivers over the local network |
| `com.google.android.gms.permission.AD_ID` | Advertising-ID access where available and permitted for the selected ad provider |
| `ACCESS_NETWORK_STATE` | Checking connectivity for Wi-Fi-only downloads and finding the local network address for casting |
| `ACCESS_WIFI_STATE` | Checking Wi-Fi state for local cast discovery |
| `CHANGE_WIFI_MULTICAST_STATE` | Receiving multicast discovery traffic to find compatible receivers on the local network |
| `FOREGROUND_SERVICE` | Keeping active downloads and cast playback running when Vidlr is in the background |
| `FOREGROUND_SERVICE_DATA_SYNC` | Required foreground service type for background file download operations |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Continuing user-initiated playback on the selected cast receiver while Vidlr is in the background |
| `POST_NOTIFICATIONS` | Displaying download progress and cast playback notifications (Android 13+) |
| `WRITE_EXTERNAL_STORAGE` (Android 9 and below only) | Writing downloaded files to external storage on older Android versions |
| `WAKE_LOCK` | Preventing the CPU from sleeping during active downloads to ensure file integrity |

---

## User controls

- **Download folder**: Can be changed at any time in Settings
- **Casting** can be stopped with **Stop playback** or by disconnecting the receiver.
- **Wi-Fi only downloads**: Can be toggled in Settings to prevent downloads over mobile data
- **Clear browser data**: Cookies, cache, and web storage can be fully cleared from Settings
- **Desktop mode**: Each browser tab can be switched between mobile and desktop user-agent independently
- **Tab limit**: Free users can open up to 2 browser tabs; Pro users have no limit
- **Ad personalisation**: Use Android's advertising-ID controls and the selected provider's privacy choices: [Start.io](https://www.start.io/policy/privacy-policy/) or [Unity/ironSource](https://unity.com/legal/game-player-and-app-user-privacy-policy); older AdMob releases use Google's advertising controls

---

## Security

All on-device data is stored within the Android application sandbox. Downloaded files are written to a user-selected folder in external storage. No data is transmitted to servers operated by this app.
