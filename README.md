<p align="center">
  <img src="assets/brand/app-icon-256.png" alt="WiFi Access" width="128" height="128">
</p>

<h1 align="center">WiFi Access</h1>

<p align="center">
  <b>See every network around you.</b><br>
  A fast, tiny, free Wi-Fi scanner and speed tester for Android.
</p>

<p align="center">
  <a href="https://github.com/stxrg4zrr/WIFI-ACCESS-/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stxrg4zrr/WIFI-ACCESS-?style=flat-square&color=2196f3"></a>
  <a href="https://github.com/stxrg4zrr/WIFI-ACCESS-/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/stxrg4zrr/WIFI-ACCESS-/total?style=flat-square&color=2196f3"></a>
  <img alt="Android 5.0+" src="https://img.shields.io/badge/Android-5.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white">
  <img alt="Version 2.0" src="https://img.shields.io/badge/version-2.0-555?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-2ecc71?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/stxrg4zrr/WIFI-ACCESS-/releases/latest"><b>⬇ Download APK</b></a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-install">Install guide</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="https://github.com/stxrg4zrr/WIFI-ACCESS-/issues">Report a bug</a>
</p>

<p align="center">
  <img src="docs/media/banner.png" alt="WiFi Access banner" width="100%">
</p>

---

WiFi Access shows you the Wi-Fi networks around you in one clean, dark screen: who's strongest, which channel they sit on, and what you're connected to right now. When something feels slow, one tap runs a speed test. Pull down to refresh, tap **Go to Wi-Fi settings** to connect.

Free, no ads, no account, no tracking. Just a small APK.

## ✨ Why WiFi Access

| | |
|---|---|
| 📡 **Live network scan** | Every nearby access point in a single list, with signal strength shown as colour-coded bars: green is strong, amber is fair, red is weak. |
| 🔌 **Current connection** | The network you're on, front and centre, with signal and channel details at a glance. |
| 🔄 **Pull to refresh** | Swipe down and the list rescans instantly. No menus. |
| 🚀 **Built-in speed test** | A one-tap download test against Cloudflare's speed servers, with a live Mbps readout. |
| 🕘 **History** | Quickly revisit the Wi-Fi connections you've used before. |
| ⚙️ **One-tap Wi-Fi settings** | Jump straight to Android's Wi-Fi settings to connect or switch networks. |
| 🌙 **Easy on the eyes** | A deep dark theme with a calm blue accent, locked to portrait for one-handed use. |
| 🪶 **Tiny & private** | Small download, no account, no analytics, no ads. |

<p align="center">
  <img src="docs/screenshots/overview.png" alt="WiFi Access: scan, speed test and history" width="100%">
</p>

## ⬇ Install

1. Download **`WiFi_Access.apk`** from the [**latest release**](https://github.com/stxrg4zrr/WIFI-ACCESS-/releases/latest).
2. Open the file on your phone. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Tap **Install**, then open **WiFi Access**.
4. When asked, allow **Location**. Android requires it for any app that scans nearby Wi-Fi (see [why](#-permissions)).

| | |
|---|---|
| **Requires** | Android 5.0 (Lollipop) or newer |
| **Version** | 2.0 |
| **Package** | `com.st4.r2k` |
| **Size** | ≈ 6.4 MB |

> **"Install blocked" or "Unsafe app" warning?** The APK is distributed directly from GitHub rather than the Play Store, so Android shows its standard warning for sideloaded apps. You can check the file against the SHA-256 listed on the release page before installing.

## 📸 Screenshots

|  |  |
|---|---|
| <img src="docs/screenshots/home.png" width="300" alt="Home screen"> | <img src="docs/screenshots/speed-test.png" width="300" alt="Speed test"> |
| **Scan** — current connection and every nearby network | **Speed test** — one tap, live Mbps |

<p align="center">
  <img src="docs/screenshots/history.png" width="300" alt="History">
  <br><b>History</b> — your saved Wi-Fi connections
</p>

## 🔐 Permissions

WiFi Access asks only for what Wi-Fi scanning needs.

| Permission | Why |
|---|---|
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Android treats nearby Wi-Fi names as location data, so scanning requires it. Your location is **never** read, stored or sent. |
| `ACCESS_WIFI_STATE` / `CHANGE_WIFI_STATE` | Read the current connection and trigger a fresh scan. |
| `ACCESS_NETWORK_STATE` | Check that you're online before a speed test. |
| `INTERNET` | Only used by the speed test, which downloads a test file from Cloudflare. |

## 🧠 How it works

- **Scan.** Android's Wi-Fi manager reports every access point in range. WiFi Access sorts them, converts signal to bars, and refreshes whenever you pull down.
- **Speed test.** The app downloads a 50 MB test file from `speed.cloudflare.com` and measures the throughput as it streams, so you see the speed climb in real time. The file is discarded afterwards.
- **Settings shortcut.** Connecting is handled by Android itself; the button simply opens the system Wi-Fi screen.

## 🛠 Build from source

Open the project in **Android Studio** (or Sketchware Pro) and build:

```bash
git clone https://github.com/stxrg4zrr/WIFI-ACCESS-
cd WIFI-ACCESS-
./gradlew assembleRelease
```

The signed APK lands in `app/build/outputs/apk/release/`.

## ❓ FAQ

**Is it really free?**
Yes. MIT-licensed, no ads, no account, no in-app purchases.

**Why does a Wi-Fi app need Location?**
Android hides nearby network names unless an app has Location permission, because Wi-Fi names can reveal where you are. WiFi Access doesn't use your location for anything else.

**Does the speed test use a lot of data?**
One test downloads about 50 MB. On a metered mobile connection, use it sparingly.

**The list is empty.**
Make sure Wi-Fi and Location are both switched on, then pull down to refresh.

**Can it connect me to any network?**
No. It shows what's around you; connecting happens through Android's own Wi-Fi settings and, for protected networks, needs the network's real password.

**Does it work on Android 14?**
Yes, it targets Android 14 (API 34) and supports back to Android 5.0.

## 🤝 Contributing

Bug reports, ideas and pull requests are welcome. Open an [issue](https://github.com/stxrg4zrr/WIFI-ACCESS-/issues) or send a PR. If WiFi Access saves you a trip to the router, **a ⭐ on this repo helps other people find it.**

## 📄 License

[MIT](LICENSE). Use it, change it, share it.

WiFi Access is an independent project and is not affiliated with Google, Cloudflare or any router manufacturer. Please scan and connect only to networks you own or have permission to use.
