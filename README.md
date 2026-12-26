# TorBox Streaming Setup Guide

**English** | [Русский](README.ru.md)

One TorBox account and one addon link, used on **any device**: Android TV, Google TV,
Fire TV, Apple TV, phones, tablets, computers, and Samsung or LG TVs.

> **Status:** written from sources. No device section has been fully tested end to end yet, and all devices are in the same position.
> **Last checked:** 2026-12-26, from official repositories and search results. Items marked with an older date were not re-checked.
> Menu names are given as the apps show them. Items nobody has confirmed are collected in [Still to verify](#still-to-verify).

## Contents

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Part 1 – Shared setup (do once, works on every device)](#part-1--shared-setup-do-once-works-on-every-device)
  - [1.1 TorBox account and API key](#11-torbox-account-and-api-key)
  - [1.2 AIOStreams (the aggregator)](#12-aiostreams-the-aggregator)
  - [1.3 Choosing streams that play smoothly](#13-choosing-streams-that-play-smoothly)
  - [1.4 When the results look wrong](#14-when-the-results-look-wrong)
- [Part 2 – Set up your device](#part-2--set-up-your-device)
  - [2.1 Choose the app](#21-choose-the-app)
  - [2.2 Add the addons (same in every app)](#22-add-the-addons-same-in-every-app)
  - [2.3 Android TV, Google TV and Fire TV](#23-android-tv-google-tv-and-fire-tv)
  - [2.4 Apple TV](#24-apple-tv)
  - [2.5 Phones and tablets](#25-phones-and-tablets)
  - [2.6 Windows, macOS and Linux](#26-windows-macos-and-linux)
  - [2.7 Samsung and LG TVs](#27-samsung-and-lg-tvs)
  - [2.8 Roku and everything else](#28-roku-and-everything-else)
  - [2.9 Built-in or external player?](#29-built-in-or-external-player)
- [Part 3 – Troubleshooting](#part-3--troubleshooting)
- [Reference](#reference)
  - [Nuvio's native TorBox integration](#nuvios-native-torbox-integration)
  - [Apple platforms: which apps are available](#apple-platforms-which-apps-are-available)
  - [Fusion, if you already have it](#fusion-if-you-already-have-it)
  - [Stremio's own app and player on Apple TV](#stremios-own-app-and-player-on-apple-tv)
  - [Glossary](#glossary)
  - [Field notes from users](#field-notes-from-users)
  - [Still to verify](#still-to-verify)
  - [My configuration record](#my-configuration-record)
  - [Sources](#sources)

---

## Quick start

You need a TorBox plan (Essential or higher), the device you want to watch on, and a
phone or computer for the web steps.

| # | Do this | Where | Details |
|---|---|---|---|
| 1 | Subscribe to TorBox and copy the API key | torbox.app | [1.1](#11-torbox-account-and-api-key) |
| 2 | Configure AIOStreams with that key and copy the manifest URL | Browser | [1.2](#12-aiostreams-the-aggregator) |
| 3 | Install an app for your device | Your device | Table below |
| 4 | Add AIOStreams, plus a catalog addon if the app has none | The app | [2.2](#22-add-the-addons-same-in-every-app) |
| 5 | Turn on frame-rate matching, if your device has it | Device settings | Your device's section |
| 6 | Only if playback is poor: switch to an external player | The app | [2.9](#29-built-in-or-external-player) |

**Pick your device**

| Device | App to start with | Alternatives | Section |
|---|---|---|---|
| Android TV, Google TV, Nvidia Shield | Stremio or Nuvio (both free) | AIOStreams app | [2.3](#23-android-tv-google-tv-and-fire-tv) |
| Fire TV with Fire OS | Stremio (Amazon Appstore) | Nuvio (APK) | [2.3](#23-android-tv-google-tv-and-fire-tv) |
| Fire TV with Vega OS | Nuvio, through its installer | – | [2.3](#23-android-tv-google-tv-and-fire-tv) |
| Apple TV | Vidi (paid) | Sideloaded apps | [2.4](#24-apple-tv) |
| Android phone or tablet | Stremio or Nuvio (both free) | AIOStreams app | [2.5](#25-phones-and-tablets) |
| iPhone or iPad | Vidi (paid) | Stremio Web, sideloaded apps | [2.5](#25-phones-and-tablets) |
| Windows, macOS, Linux | Stremio (free) | Nuvio (beta), AIOStreams app | [2.6](#26-windows-macos-and-linux) |
| Samsung or LG TV | Stremio (TV's app store) | Nuvio, through its installer | [2.7](#27-samsung-and-lg-tvs) |
| Roku | No native app | Plug in another streaming device | [2.8](#28-roku-and-everything-else) |

---

## How it works

![Four boxes in a row: TorBox passes an API key to AIOStreams, which passes a manifest URL to an app such as Stremio, Nuvio or Vidi, which passes a stream link to a built-in or external video player. The first two are shared across devices, the last two change per device.](images/01-architecture.webp)

| Layer | What we use | Device-specific? |
|---|---|---|
| Debrid service | TorBox | No – one account for everything |
| Aggregator addon | AIOStreams (ElfHosted public instance) | No – one manifest URL for everything |
| Front-end app | Stremio, Nuvio, Vidi or another Stremio-compatible app | **Yes** |
| Video player | The app's own, or an external one | **Yes** |

Because the first two layers are shared, adding another device later only means
choosing an app for it and pasting the same manifest URL.

---

## Part 1 – Shared setup (do once, works on every device)

Do this on a computer or phone browser. It is far easier than typing on a TV remote.

### 1.1 TorBox account and API key

1. Create an account at <https://torbox.app> and pick a plan.

   | Plan | Price (checked 2026-12-26) | Download slots | Usenet | Notes |
   |---|---|---|---|---|
   | Free | $0 | 1 | No | No API access or third-party apps |
   | **Essential** | $3/mo or $33/yr | 3 | No | **Minimum for this setup** |
   | Standard | $5/mo or $55/yr | 5 | No | More simultaneous downloads |
   | Pro | $10/mo or $110/yr | 10 | Yes | Only plan with Usenet |

   Prices move with promotions, so confirm on <https://torbox.app/pricing>.
2. Open **Settings** → **Account** (<https://torbox.app/settings>) and scroll to **API Key**.
3. Click **Copy API Key**.

A picture of that screen (older interface) is in this
[TROYPOINT Insider thread](https://troypointinsider.com/t/how-to-setup-torbox-in-kodi-stremio-apks/147402?page=4).

> **Treat the API key like a password.** It gives full access to the account.
> If it ever leaks, use **Get New API Key** on the same page, then update AIOStreams.

#### Two ways to connect TorBox

| | Key in the addon | Native integration in the app |
|---|---|---|
| How it works | You paste the TorBox API key into AIOStreams. The addon checks TorBox and returns ready-to-play links | You link TorBox inside the app. Addons return raw torrent hashes with **no key**, and the app resolves them through your account |
| Works in | Every Stremio-compatible app | Nuvio only (TorBox and Premiumize) |
| Who holds the key | The addon's server | Only your device |
| Used in this guide | **Yes** | No; see [Nuvio's native TorBox integration](#nuvios-native-torbox-integration) |

Do not mix the two on the same addon: an addon that has your key returns finished
links, so the app's own integration is silently skipped.

TorBox no longer has its own Stremio-style addon, which is why the first route goes
through AIOStreams.

### 1.2 AIOStreams (the aggregator)

Configure page: <https://aiostreams.elfhosted.com/stremio/configure>

AIOStreams asks several source addons for streams at once, then filters, sorts and
formats the results into a single list.

![The six sections of the AIOStreams configure page in order: About, Services, Addons and Marketplace, Filters, Formatter, Save and Install, with the action to take in each.](images/02-aiostreams-steps.webp)

#### What to prepare

- Your TorBox API key (from 1.1) and the name of your TorBox plan.
- A password you do not use anywhere else. AIOStreams encrypts the config with it and
  **there is no reset** if it is lost.
- If you use a template: a free **TMDB API key** (the 32-character *API Key*, not the
  *Read Access Token*). Some instances supply their own, in which case the field can
  stay empty.

#### Limits of the public instance

It is shared and free, so:

- Rate limits apply: 100 requests, refilled at one a minute, shared by all devices on
  your internet connection.
- Only debrid and Usenet streams are served.
- Torrentio, AnimeKitsu and torrent catalogs are disabled.
- The number of addons is capped.

If those limits get in the way, the options are a paid private ElfHosted instance,
another community instance, or self-hosting. Options can differ by instance and version.

#### Path A: start from a template (shorter)

1. Open the configure page. It lands on **About** with a **Get started** card.
2. Choose **Browse setups** and pick a template (Tam-Taro's are the best known).
3. Select **TorBox** as the only service, and paste the API key.
4. In the options step, choose your **TorBox Tier** and enter the TMDB API key if asked.
5. Go to [Save and copy the manifest URL](#save-and-copy-the-manifest-url).

A template supplies **streams only, no catalogs**. Unless your app already has catalogs,
add a separate catalog addon; see [2.2](#22-add-the-addons-same-in-every-app).

#### Path B: build it manually

1. Open the configure page and choose **Start setup**.
2. **Services** → switch on **TorBox** → **Configure** (or the gear icon) → paste the
   API key and save the service settings.
3. **Addons → Marketplace** → add **two or three** source addons, not more.
   AIOStreams waits for every addon to answer or hit its **Timeout**, so one slow
   addon delays the whole list, and more addons mean more duplicates.
4. **Filters** – set these three first:
   - **Resolution:** put 2160p or 1080p at the top of *Preferred Resolutions*.
     Avoid *Required Resolutions* unless you want titles without that resolution
     to show nothing at all.
   - **Language:** prefer your languages so they rank first.
   - **Result Limits:** cap results per resolution to keep the list readable.
   - *Regex* and *Stream Expression* tabs are advanced; leave them alone at first.
5. **Formatter** – controls what each stream line shows. Options include Prism,
   Tamtaro, Google Drive, Minimalistic, Torrentio, Torbox and Custom. Pick one where
   **file size and codec are visible** (see [1.3](#13-choosing-streams-that-play-smoothly)).

#### Save and copy the manifest URL

1. Open **Save & Install**, enter the password, confirm, select **Create**.
2. **Store the UUID and the password in a password manager.** Both are needed to
   edit the config later.
3. Copy the **Direct Manifest URL** (older versions call it **Copy install link** or
   **Copy URL**). It contains your UUID and ends in `manifest.json`. Keep it private.

#### Changing the config later

1. Open the configure page and sign in with **UUID + password**.
   (Until you sign in the page looks blank. Nothing is lost.)
2. Make changes → **Save & Install** → **Save**.
3. Most changes apply immediately on every device. A reinstall in the app is only
   needed in a few cases, such as renaming or reordering catalogs or adding the first
   addon of a new type.

Tip: export a backup from **Save & Install** before applying a template update.

For pictures of the configure page, see the
[Corelab Stremio setup guide](https://corelab.tech/stremio-setup-guide/) and the
[Stremio Perfect Setup AIOStreams step](https://luckynumb3rs.github.io/stremio-perfect-setup/guide/3-AIOStreams-Setup/).
They may show older versions.

### 1.3 Choosing streams that play smoothly

This applies to every device. Most stutter comes from picking a file that is too
heavy for the connection or the player.

![Bar chart of typical file sizes for a two-hour film: 1080p WEB-DL 4 to 10 GB, low stutter risk; 4K WEB-DL 10 to 25 GB, low risk; 4K BluRay encode 20 to 40 GB, medium risk; 4K REMUX 50 to 80 GB, high risk.](images/05-file-size-guide.webp)

The sizes in the chart are illustrative, not measured data. The risk labels assume a
constrained connection; a wired connection handles large files if TorBox's actual
throughput and the player keep up.

| Two-hour file size | Average bitrate |
|---|---:|
| 10 GB | 11.1 Mbps |
| 25 GB | 27.8 Mbps |
| 40 GB | 44.4 Mbps |
| 80 GB | 88.9 Mbps |

Peak bitrate can be considerably higher than the average, so leave headroom.

**Rules of thumb**

- Prefer results marked as **cached**. Uncached ones have to download first.
- A 10–25 GB 4K WEB-DL is the practical sweet spot. Try REMUX only after smaller
  files play cleanly.
- Read the stream line before pressing play: size, codec, HDR type and audio format
  are all there if the formatter shows them.
- To hide heavy files for good: AIOStreams → **Filters** → set a maximum size per
  resolution, or exclude the REMUX quality. The change applies on every device.

### 1.4 When the results look wrong

These problems come from the addon and filter setup, not from the device.

| Symptom | Likely cause | What to check |
|---|---|---|
| No sources for a title that works elsewhere | The addon URL in this app is not the same configuration as the one that works; a required filter excludes everything; the addon timed out | Copy the exact manifest URL from the working app. Remove *Required* filters and retry. Try a second title to rule out a one-off |
| Only results in the wrong language, or poor quality | Language preference is missing or set in the wrong place; result limits cut the list before your language appears | Set preferred languages in the addon (AIOStreams → Filters → Language). If the app has its own result filters, set them there too. Raise the result limits |
| Results differ between two apps | The apps use different addon URLs, or one app applies its own filters on top | Compare the installed addon URLs. Look for a second layer of filters in the app's settings |
| The app's native TorBox integration seems to do nothing | The addon still has a TorBox key, so it returns finished links | Use a keyless copy of the addon for the integration; see [Two ways to connect TorBox](#two-ways-to-connect-torbox) |
| Fewer results after turning on a native integration | The addon instance does not return raw torrent results | The public ElfHosted AIOStreams instance does not; use another instance or the key-in-addon route |

**Two layers of filters.** Where an app has its own debrid integration, results are
filtered twice: first by the addon, then by the app. A language or quality missing
from either layer disappears from the list.

---

## Part 2 – Set up your device

![Six steps that apply to every device: install the app, add the AIOStreams manifest URL, add a catalog addon if the app has none, test a title, match the frame rate in the device settings, and switch to an external player only if needed.](images/03-device-steps.webp)

Read 2.1 and 2.2, then go to the section for your device. The device sections are in
no order of preference and all follow the same layout.

### 2.1 Choose the app

Any app that runs Stremio addons will do. These cover nearly every device:

| App | Price | Where it runs | Catalogs included? |
|---|---|---|---|
| **Stremio** | Free | Android TV, Fire TV (Fire OS), Android, Windows, macOS, Linux, Samsung, LG; sideloaded on Apple devices | Yes (Cinemeta) |
| **Nuvio** | Free, open source | Android TV, Fire TV, Android, computers (beta); Samsung, LG and Vega OS through an installer; iPhone and iPad through AltStore or SideStore | No, starts empty |
| **Vidi** | $4.99 once (US store) | Apple TV, iPhone, iPad | No, starts empty |
| **AIOStreams app** | Free | Android, Android TV, Fire TV (Fire OS), computers; beta on Apple devices, Samsung and LG | Not checked |

The AIOStreams app works differently: it signs in to your AIOStreams configuration
instead of taking a manifest URL. Whether that works with the free public instance
has not been checked, so this guide does not build on it.

### 2.2 Add the addons (same in every app)

| Addon | What it gives | Manifest URL |
|---|---|---|
| **AIOStreams** | The stream links from TorBox | Your private URL from [1.2](#12-aiostreams-the-aggregator) |
| **A catalog addon** (not needed in Stremio) | Home screen rows, search, posters, episode lists | Cinemeta, Stremio's official one: `https://v3-cinemeta.strem.io/manifest.json` |

| App | Where to paste the URL |
|---|---|
| Stremio | **Addons → Add addon**. Easiest on a computer or at <https://web.stremio.com>: addons follow your Stremio account, so sign in on the TV with the same account |
| Nuvio | **Settings → Addons → Add Addon**, paste into **Addon URL**, then **Install Addon**. Newer versions may list Addons under **Content and Discovery**. Do not use **Plugins**: that is a separate system |
| Vidi | **Settings → Manage Addons → Add Addon**. Addons added on an iPhone or iPad sync to Apple TV through iCloud |

In Nuvio, keep the catalog addon at the top of the addon list.

**Check that it works**

1. The home screen shows catalog rows and search finds titles.
2. Open a movie or episode. Stream lines from AIOStreams with TorBox links are listed.

If either fails, see [Part 3](#part-3--troubleshooting).

### 2.3 Android TV, Google TV and Fire TV

**Install**

| Device | Stremio | Nuvio |
|---|---|---|
| Android TV, Google TV, Nvidia Shield | Google Play | [Google Play](https://play.google.com/store/apps/details?id=com.nuvio.app) or [APK](https://github.com/NuvioMedia/NuvioTV/releases/latest) (built for Android 7.0 or later) |
| Fire TV with **Fire OS** | Amazon Appstore | APK from the link above, sideloaded |
| Fire TV with **Vega OS** | Not listed for these models | [Nuvio TV Installer](https://github.com/NuvioMedia/NuvioTVSmart-Installer) 2.2.0 or later, run on a computer or phone. Needs a free Amazon developer account |

**Which Fire TV do I have?** Open **Settings → My Fire TV → About**. A software version
starting with 1 or 2 means Vega OS, which cannot run Android apps or Downloader.
Known Vega models: Fire TV Stick 4K Select (2025), Fire TV Stick HD (2nd gen, 2026)
and Fire TV Stick 4K (3rd gen, 2026).

**Player**

- Stremio: **Settings → Playback → Default player → External player**, then pick a
  stream and choose the player when Android asks. Free options: Just Player, MX Player, VLC.
- Nuvio: the **Playback Engine** setting offers ExoPlayer, Libmpv (beta) or Auto. Try the
  other engine first. The **Player** setting switches to an external app.

**System settings**

- **Google TV and Android TV:** **Settings → Display & Sound → Match content frame rate**.
  Choose the option that allows matching (labels vary: *Always*, *Seamless*, *Non-seamless*).
- **Fire OS:** **Settings → Display & Sounds → Display → Match Original Frame Rate: On**.
  *Video Resolution* must be set to *Auto*. Not every model has this option.
- The app has to support matching too. In Nuvio it is **Auto Frame Rate & Resolution**.

**Good to know**

- Dolby Vision, Atmos, TrueHD and DTS support depends on the box, the TV and the
  receiver. Check the specifications of your exact model.

### 2.4 Apple TV

**Install**

1. Open the **App Store**, search for **Vidi** and buy **Vidi · Media Center**
   (tvOS 17 or later). The same purchase covers iPhone and iPad.
2. Add both addons from [2.2](#22-add-the-addons-same-in-every-app), most easily on an iPhone or iPad.

Stremio-type apps are often removed from the App Store. For other options and what
is currently gone, see [Apple platforms](#apple-platforms-which-apps-are-available).

**Player**

- Vidi uses KSPlayer by default, with a VLC engine as an option.
- It can also hand playback to **Infuse** or **VLC**. Install the player, open it once,
  then select it in Vidi's **Settings**. *(The exact menu label is not confirmed.)*
- **Infuse** plays Dolby Vision (profiles 5 and 8) and E-AC3 Atmos. These need Pro: $1.99/mo,
  $16.99/yr or $99.99 lifetime.
- **VLC** is free, but no source shows Dolby Vision or Atmos support on Apple TV.

**System settings**

- **Settings → Video and Audio → Match Content:** turn on **Match Frame Rate** and
  **Match Dynamic Range**.
- **Settings → Video and Audio → Format:** choose **4K SDR**, so HDR only switches on
  for HDR content.
- **Audio Format → Change Format: Off**.

**Good to know**

- Vidi plays HTTP streams only. TorBox links are HTTP, so this fits.
- AIOStreams has not been tested in Vidi for this guide.
- Progress tracking with an external player is only approximate.
- Infuse decodes TrueHD and DTS-HD to multichannel PCM, so TrueHD Atmos and DTS:X
  play as ordinary surround.

### 2.5 Phones and tablets

**Install**

| Device | App | How |
|---|---|---|
| Android | Stremio | Google Play, or the APK from [stremio.com/downloads](https://www.stremio.com/downloads) |
| Android | Nuvio | [Google Play](https://play.google.com/store/apps/details?id=com.nuvio.app) or [APK](https://github.com/NuvioMedia/NuvioMobile/releases/latest) |
| iPhone, iPad | Vidi | [App Store](https://apps.apple.com/app/vidi-media-center/id6648776878), iOS 17 or later |
| iPhone, iPad | Stremio Web | <https://web.stremio.com> in the browser |
| iPhone, iPad | Nuvio | AltStore or SideStore, using the source URL in the [NuvioMobile README](https://github.com/NuvioMedia/NuvioMobile) |

**Player**

- Stremio: **Settings → Player → Play in external player**. Android: Just Player, MX Player or
  VLC. iPhone and iPad: Infuse, Outplayer, VLC or VidHub.
- Nuvio on Android: the **Player** setting switches to an external app.
- Vidi: Infuse, VLC or Outplayer. Outplayer does not report progress back.

**System settings**

- None needed. On mobile data, set a size limit in AIOStreams ([1.3](#13-choosing-streams-that-play-smoothly)).

**Good to know**

- Sideloaded iPhone apps signed with a free Apple Account expire after 7 days and must be refreshed.

### 2.6 Windows, macOS and Linux

**Install**

| App | Windows | macOS | Linux |
|---|---|---|---|
| Stremio, from [stremio.com/downloads](https://www.stremio.com/downloads) | Installer | Installer | Flatpak or Debian/Ubuntu package |
| Nuvio Desktop (**beta, for testers**), from [GitHub](https://github.com/NuvioMedia/NuvioDesktop/releases) | MSI | DMG | DEB, RPM, Flatpak or AppImage |

**Player**

- Stremio: **Settings → Player → Play in external player**.
- Windows: VLC. The M3U playlist option opens other players, such as mpv or MPC-HC.
- macOS: IINA or Infuse.
- Linux: sources mention only the M3U playlist option.

**System settings**

- Turn on HDR in the operating system if you have an HDR screen.
- Computers do not match the frame rate automatically. If pans judder on a TV, set
  the display's refresh rate to 24 Hz by hand.

**Good to know**

- This is the easiest place to install and test the addons before moving to a TV.

### 2.7 Samsung and LG TVs

**Install**

| TV | Stremio | Nuvio |
|---|---|---|
| Samsung (Tizen) | TV's app store. Stremio's download page says 2019 or newer, its help centre says 2021 or newer | [Nuvio TV Installer](https://github.com/NuvioMedia/NuvioTVSmart-Installer): 2017 or newer (Tizen 3+) |
| LG (webOS) | LG Content Store, 2020 or newer. Reported missing on some 2024 and 2026 models and in some regions | Same installer: 2016 or newer (webOS 3+) |

Nuvio is not in either TV store. In short, the installer route is:

- **Samsung:** open **Apps**, press 12345 on the remote, enable Developer Mode, enter the
  IP address of the computer or phone running the installer, and restart the TV. Then
  choose the TV in the installer.
- **LG:** install LG's **Developer Mode** app, sign in with an LG developer account, turn on
  Developer Mode and Key Server, then enter the TV's IP address and passphrase in the installer.

**Player**

- Apps use the TV's own video player. On LG, Stremio does not let you choose another one.
- If a file does not play, pick a different release: the TV decides which formats work.

**System settings**

- No frame-rate setting was found in the sources for these TVs.

**Good to know**

- LG Developer Mode lasts 1000 hours (about 41 days). When it expires, the TV removes the
  apps installed through it, so renew it in time.
- If the app is missing or files often fail, an external streaming device is the more reliable choice.

### 2.8 Roku and everything else

- **Roku:** there is no native Stremio app. Mirroring from a phone, or the third-party
  *Stroku* bridge, are workarounds. Another streaming device in the TV's HDMI port is simpler.
- **Any device with a browser:** try <https://web.stremio.com>.
- **Devices with a Jellyfin app** (Infuse and Swiftfin also count): a Jellyfin-compatible
  server can expose the AIOStreams library. Plan on a private or self-hosted instance.

**Adding a device to this guide?** Use the same headings as the sections above:
*Install, Player, System settings, Good to know*, plus a row in the
[Quick start](#quick-start) table.

### 2.9 Built-in or external player?

![Decision tree: if the app's built-in player plays your files well, keep it. If not, and your device allows an external player, use Just Player, MX Player or VLC on Android, Infuse or VLC on Apple devices, and VLC or IINA on computers. If the device does not allow one, as on Samsung and LG TVs, pick a smaller or different release.](images/04-player-choice.webp)

Start with the built-in player. Move to an external one only if you see stutter,
missing sound, wrong colours or unnamed audio tracks.

| Player | Runs on | Cost | Notes |
|---|---|---|---|
| **VLC** | Nearly everything | Free | Plays most codecs. Weak on Dolby Vision |
| **Just Player** | Android, Android TV, Fire OS | Free | Based on ExoPlayer |
| **MX Player** | Android, Android TV, Fire OS | Free version available | Common choice on Android |
| **Infuse** | Apple TV, iPhone, iPad, Mac | Free tier; Pro is paid | Dolby Vision and E-AC3 Atmos in Pro. Syncs with Trakt |
| **Outplayer** | iPhone, iPad | Free version available | **Not on Apple TV** |
| **IINA** | macOS | Free | Based on mpv |

Watch progress is usually less exact with an external player, because the app cannot
always see where you stopped.

---

## Part 3 – Troubleshooting

These apply to every device unless a row says otherwise. For missing, wrong or
differing results, start with [1.4](#14-when-the-results-look-wrong).

**Setup**

| Symptom | Likely cause | Fix |
|---|---|---|
| Home screen is empty, search finds nothing | No catalog addon (Nuvio and Vidi start empty) | Add Cinemeta or another catalog addon ([2.2](#22-add-the-addons-same-in-every-app)) |
| Addon will not add, or only **Configure** is offered | URL is not a configured manifest | Use the full URL ending in `manifest.json` |
| Nuvio rejects the link | It was pasted under **Plugins** | Paste it under **Addons** |
| Addon added on one device is missing on another | Different account, or sync is off | Stremio: same Stremio account on both. Vidi: same Apple Account, iCloud on |
| Titles open but no streams are listed | Wrong API key, plan lapsed, addon timeout, a *Required* filter, or a rate limit | Check the TorBox plan; re-paste the key in AIOStreams → Services; relax the filters; wait and retry |
| "Public rate-limit exceeded" | The public instance's allowance is used up. All devices on your home connection share it | Wait: it refills on its own. Otherwise use another instance |
| Stream list is slow | Too many addons or long timeouts | Keep 2–3 addons; lower their **Timeout** |
| AIOStreams config page appears empty | Not signed in | Sign in with UUID + password |
| App cannot be installed on a new Fire TV Stick | Vega OS | See [2.3](#23-android-tv-google-tv-and-fire-tv) |
| App vanished from an LG TV | Developer Mode expired | Renew it and reinstall ([2.7](#27-samsung-and-lg-tvs)) |

**Playback**

| Symptom | Likely cause | Fix |
|---|---|---|
| Stutter or crash in the built-in player only | Player limits | Try another engine or an external player ([2.9](#29-built-in-or-external-player)) |
| Stutter in **every** player | Throughput, server congestion or decoding limits | Pick a smaller file ([1.3](#13-choosing-streams-that-play-smoothly)). Use Ethernet, or 5 / 6 GHz Wi-Fi |
| Regular micro-judder on pans | Frame rate mismatch | Turn on frame-rate matching in your device's section |
| Long buffering before start | Stream not cached on TorBox | Choose results marked as cached; exclude uncached ones in AIOStreams filters |
| Video without sound | Audio format not supported by the player, TV or receiver | Try another player, or an AAC / plain Dolby Digital release |
| Washed-out, green or purple picture | Dolby Vision file on a player or screen without Dolby Vision | Pick an SDR or HDR10 release, or a player that supports it |
| Audio tracks have no names | Player does not show track titles | Try another player; pick a release with one audio track |
| External player does not open | Not installed, never launched, or not selected | Open it once, then select it again in the app |
| Resume point is off after external playback | The app only estimates external progress | Use the built-in player, or the external player's own resume |

---

## Reference

### Nuvio's native TorBox integration

An alternative to keeping the TorBox key in AIOStreams. You do not need it: the manifest
URL from [1.2](#12-aiostreams-the-aggregator) works in Nuvio as it is.

1. In Nuvio open **Settings → Integrations → Connected Services**.
2. Under **Accounts** choose **Torbox** and finish the authorization in the browser
   until the status shows **Connected**.
3. Turn on **Resolve playable links**.
4. Optional: under **Link Preparation** turn on **Prepare links**; the wiki suggests preparing 2.
5. Install a source addon configured **without any debrid key**, in P2P mode. For
   Torrentio: open its configure page, leave every debrid field empty, and install that URL.
6. Set your filters under **Result Management**.

**Things to know**

- The public ElfHosted AIOStreams instance does not serve P2P results, so it cannot
  feed this integration. Use a keyless copy from another instance, or Torrentio.
- You can keep a keyed and a keyless addon installed together. Only the keyless one
  goes through the integration, and the results will overlap.
- **Status:** a May 2026 report said the feature would be dropped. The community wiki and
  ElfHosted still document it, and Nuvio's November and December 2026 beta notes include
  debrid fixes, so it appears to be alive.
- User reports put the practical gain at a few seconds of loading time.

### Apple platforms: which apps are available

Apps that run Stremio addons keep getting removed from the App Store, and some come
back later. Apple gives no public reason. Generic players such as Infuse and VLC are
not affected. Re-check before buying anything; availability can differ by country.

**Available** (Vidi and Velo confirmed in the US and Moldova stores on 2026-12-26; Velo Pro and Project Exia prices are from 2026-12-03)

| App | Where | Price | Devices | Notes |
|---|---|---|---|---|
| **Vidi · Media Center** | [App Store](https://apps.apple.com/app/vidi-media-center/id6648776878) | $4.99 once in the US store, $5.99 in the Moldova store | tvOS 17+, iPhone, iPad | Last update September 2025. Supports a subset of the Stremio addon API |
| **Velo – Media Hub** | [App Store](https://apps.apple.com/app/id6749046147) | Free; Pro $1.99/mo or $9.99/yr | tvOS 18.2+ | Stremio addons for catalogs and streams, internal player |
| **Project Exia** | TestFlight, via [projectexia.com](https://projectexia.com/guides/omni-alternative-apple-tv/) | Free; $9.99 "Lifetime" for addons | Apple TV | Beta. Details come from the developer's own site |
| **Stremio** | Sideloaded IPA from stremio.com. AltStore PAL is also reported for the EU, Brazil and Japan | Free | Apple TV, iPhone, iPad | Needs re-signing when sideloaded |
| **NuvioTV** (unofficial port) | [GitHub](https://github.com/youngchris29-art/NuvioTV/releases) | Free | Apple TV | Unsigned beta IPA, installed with Sideloadly or atvloadly. A free Apple Account signature lasts 7 days |
| **AIOStreams app** | Sideloaded, see the [AIOStreams README](https://github.com/Viren070/AIOStreams) | Free | Apple TV, iPhone, iPad | Beta |

**Not in the App Store now** (may return; installed copies are expected to keep working)

| App | Status |
|---|---|
| **Fusion – Media Center** | Reported pulled in August 2026; see [below](#fusion-if-you-already-have-it) |
| **Stremio Lite** | Removed January 2026; Stremio said it was waiting on Apple about a return |
| **Omni – Content Hub** | Reported removed August 2026 |
| **Nuvio** (iPhone, iPad) | Reported removed July 2026; now installed through AltStore or SideStore |
| **Dion – Media Center** | Reported pulled in August 2026 |
| **KDTIVI** | App Store page not loading on 2026-12-03 |
| **Flimra** | Was listed on 2026-12-03, gone from the US and Moldova stores on 2026-12-26 |

> The App Store also has a free app called *Nuvio* from the seller RGN Ventures. The
> Nuvio project does not link to it, so do not assume it is the same app.

Previously downloaded apps can sometimes be reinstalled from your App Store purchase history.

### Fusion, if you already have it

Fusion – Media Center is an Apple TV app. Its App Store page stopped loading (see
[Apple platforms](#apple-platforms-which-apps-are-available)), but an installed copy
keeps working. It needs tvOS 26 or later.

- **Add AIOStreams:** **Settings → Addons**, paste the manifest URL, select **Add**.
  It should then appear under **Installed Addons**.
- **External player:** **Settings → Video Player**. The player can be chosen per
  media type. Fusion's App Store listing named Infuse and VLC; the community guide
  only documents Infuse.
- **Progress with an external player:** turn on **Sync After External Playback**
  (expected under **Settings → Progress**; exact location not confirmed).
- **Trakt:** **Settings → Accounts → Trakt → Connect to Trakt**, then
  **Settings → Progress → Trakt** for *Scrobble Playback* and *Sync Now*. If progress
  looks wrong, switch to **Local**, play one thing, switch back and sync again.
- **Built-in player:** built on FFmpeg and AVFoundation. App Store reviews reported
  streams and the app crashing mid-playback.
- Community guide: <https://guide.betterer.cc/>

### Stremio's own app and player on Apple TV

Stremio is a good choice on most devices. This section explains why it is not the first
suggestion on Apple TV.

**Availability**

- *Stremio Lite* reached the tvOS App Store in October 2025 and was removed again in
  January 2026. It may still be installed on devices that got it back then.
- The official route today is an IPA that you sideload and re-sign yourself.

**The player**

- Stremio's Apple TV app plays video with a built-in player based on **KSPlayer**
  (its release notes mention KSPlayer updates).

**Audio track names are not shown** *(our own observation on Apple TV 4K)*

A video file can hold several audio tracks. Each one carries metadata: language,
a title (for example "English 5.1 Atmos", "Commentary" or the name of a dub),
codec and channel layout. In Stremio's player on Apple TV the audio menu does not
show the track name, so tracks cannot be told apart. In practice:

- Two tracks in the same language look identical (5.1 vs stereo, film vs commentary).
- You cannot see which track is Atmos or which dub is which.
- Picking the right one means trying each track by ear.

> Status: seen on our device. No public bug report describing exactly this on
> Apple TV was found on 2026-12-03, so the cause and affected versions are not
> confirmed.

**Related problems that are publicly reported**

| Report | Platform | What happens | State on 2026-12-26 |
|---|---|---|---|
| [stremio-bugs #2111](https://github.com/Stremio/stremio-bugs/issues/2111) | Apple TV 4K (2022), tvOS 26.2, Stremio 1.3.4 | Audio track cannot be switched to another language at all | Open |
| [stremio-bugs #1776](https://github.com/Stremio/stremio-bugs/issues/1776) | Apple TV 4K (3rd gen), tvOS 26 | Frequent crashes and buffering in the internal player; Dolby Vision Profile 7 files can show a blank screen or wrong colours | Closed as fixed in January 2026; a later comment says Profile 7 still fails |
| [stremio-bugs #2946](https://github.com/Stremio/stremio-bugs/issues/2946) | Samsung TV (not Apple TV) | Audio tracks missing and labels not matching the actual audio | Open |

**What to do about it**

- Use an app from [2.4](#24-apple-tv) with an external player such as Infuse
  or VLC, which have their own audio track menus.
- If you stay on Stremio, set an external player there too. Stremio Lite's version
  history mentions VLC as an external player.
- Choose releases with a single audio track when possible.

### Glossary

- **Debrid service** – a paid service that fetches and caches files on its own
  servers and gives you a fast direct link. TorBox is one.
- **Cached** – already stored on the debrid service, so no new download is needed;
  playback still depends on network and player performance.
- **Addon** – a small web service that supplies catalogs or stream links to a
  Stremio-compatible app.
- **Catalog addon** – an addon that supplies the lists of titles, posters and
  episode data. Cinemeta is Stremio's official one.
- **Aggregator** – an addon that queries other addons and merges the results.
  AIOStreams is one.
- **Manifest URL** – the install link of an addon, ending in `manifest.json`. For
  AIOStreams it also identifies your personal config.
- **Formatter** – AIOStreams setting that decides how each stream line is displayed.
- **REMUX** – untouched disc video. Best quality, very large, most likely to stutter.
- **WEB-DL** – a streaming-service rip. Much smaller, usually the practical choice.
- **External player** – a separate app that takes over playback from the front-end app.
- **Scrobble** – reporting what you watch to Trakt automatically.
- **Usenet** – an old network of servers where files download straight from a
  provider's servers, not from other users. On TorBox it is only in the Pro plan.

### Field notes from users

Reports from people using these setups. They are observations, not verified facts,
and are kept here until someone reproduces them.

| Date | Setup | Report |
|---|---|---|
| 2026-12-04 | Apple TV 4K, Fusion | A copy of Fusion installed before the App Store removal still runs and returns streams |
| 2026-12-04 | Nuvio, native TorBox integration, two AIOStreams copies (one with the TorBox key, one without) | Finds sources fine. The keyless copy is the one picked up by the native integration. Set up a couple of months earlier and not touched since |
| 2026-12-04 | Same setup | Little practical difference with or without the integration; perhaps ten seconds saved while loading |
| 2026-12-04 | Nuvio, native TorBox integration, Torrentio without a TorBox key | One film returned no sources, another only Ukrainian-language results of poor quality. Turning the integration off and using Torrentio with the TorBox key gave the same result. The same film was fine in Stremio. Cause not established; see [1.4](#14-when-the-results-look-wrong) |
| 2026-12-04 | Same setup | The integration's own result settings did not appear to offer Russian as a language |

### Still to verify

Nobody has run these setups from start to finish for this guide. If you do, please
note the device, app version and result.

On a device:

- [ ] **Android TV / Google TV:** AIOStreams in Stremio and in Nuvio; exact frame-rate matching labels.
- [ ] **Fire TV:** the same on Fire OS; the Nuvio installer on Vega OS.
- [ ] **Apple TV:** AIOStreams and Cinemeta in Vidi; menu label for the external player; audio track names in Vidi, Infuse and VLC.
- [ ] **iPhone / iPad:** external player choice in Vidi; Stremio Web with TorBox links.
- [ ] **Computers:** external player options in the current Stremio on Windows, macOS and Linux.
- [ ] **Samsung / LG:** which model years really have Stremio in the store; which audio and HDR formats play.

From sources:

- [ ] Does the AIOStreams app work with the free public ElfHosted instance?
- [ ] Which languages Nuvio's Result Management filters offer (a user did not find Russian).
- [ ] Does VLC 4 bring Dolby Vision or Atmos to Apple TV?
- [ ] Dolby Vision Profile 7: which players handle it on which devices.
- [ ] Which AIOStreams source addons give the best results with TorBox on the public instance.
- [ ] Is the public instance enough, or do its rate limits get in the way in daily use?

### My configuration record

> This file is public. **Do not write the API key, password, UUID or manifest URL
> here.** Keep them in a password manager and note only where they live.

**Shared**

| Item | Value |
|---|---|
| TorBox plan and renewal date | |
| TorBox API key | _stored in:_ |
| AIOStreams instance | `https://aiostreams.elfhosted.com` |
| AIOStreams UUID and password | _stored in:_ |
| Manifest URL | _stored in:_ |
| Template used (if any) | |
| Source addons enabled | |
| Formatter | |
| Preferred resolutions and languages | |
| Size / quality exclusions | |

**Per device** (one row each)

| Device and OS version | App and version | Catalog addon | Player | Works? |
|---|---|---|---|---|
| | | | | |

### Sources

TorBox and AIOStreams

- TorBox pricing: <https://torbox.app/pricing>
- TorBox API authentication: <https://api-docs.torbox.app/docs/authentication>
- TorBox with Stremio-style addons: <https://docs.elfhosted.com/guides/media/torbox-stremio-addon/>
- AIOStreams setup guide (ElfHosted): <https://docs.elfhosted.com/stremio-addons/guide/aiostreams-setup/>
- ElfHosted rate limits: <https://docs.elfhosted.com/stremio-addons/guide/rate-limits/>
- AIOStreams project and apps: <https://github.com/Viren070/AIOStreams>
- AIOStreams official docs: <https://aiostreams.org/configuration/setup/>

Stremio

- Downloads for every platform: <https://www.stremio.com/downloads>
- Smart TV support: <https://stremio.zendesk.com/hc/en-us/articles/360021473791-Smart-TV>
- Bug tracker: <https://github.com/Stremio/stremio-bugs/issues>
- Missing on 2026 LG TVs: <https://github.com/Stremio/stremio-features/issues/1829>
- No Roku app, *Stroku* bridge: <https://troypoint.com/stremio-on-roku-with-stroku/>

Nuvio

- Android TV and Fire OS: <https://github.com/NuvioMedia/NuvioTV>
- Phones: <https://github.com/NuvioMedia/NuvioMobile>
- Computers: <https://github.com/NuvioMedia/NuvioDesktop>
- Samsung, LG and Vega OS: <https://github.com/NuvioMedia/NuvioTVSmart>
- AIOStreams in Nuvio (ElfHosted): <https://docs.elfhosted.com/nuvio/aiostreams-nuvio/>
- Community wiki, debrid: <https://github.com/haaihond/Nuvio-Wiki/blob/main/docs/integrations/debrid.md>
- Community wiki, addons: <https://github.com/haaihond/Nuvio-Wiki/blob/main/docs/integrations/addons.md>
- Community wiki, player settings: <https://github.com/haaihond/Nuvio-Wiki/blob/main/docs/settings/player.md>
- Report on the integration's status: <https://troypoint.com/nuvio-adds-direct-debrid-integration/>

Fire TV and Google TV

- Fire TVs with Vega OS: <https://www.aftvnews.com/these-are-the-fire-tvs-that-dont-support-sideloading-or-downloader-due-to-vega-os-replacing-fire-os/>
- Stremio in the Amazon Appstore: <https://www.aftvnews.com/stremio-is-now-in-the-official-fire-tv-appstore/>
- Google TV display settings: <https://support.google.com/chromecast/answer/10117046>

Apple

- Vidi, adding addons: <https://vidi.plomo.se/manual/add-addon>
- Vidi, supported addon features: <https://vidi.plomo.se/addons>
- Vidi, video players: <https://vidi.plomo.se/video>
- Reported App Store removals: <https://forums.macrumors.com/threads/apple-removes-multiple-media-apps-from-the-app-store.2486586/>
- Stremio on Apple devices: <https://docs.elfhosted.com/guides/media/stremio-on-apple-tv/>
- Match Content on Apple TV: <https://support.apple.com/en-us/102277>
- Fusion community guide: <https://guide.betterer.cc/>

Players

- External players by device: <https://docs.elfhosted.com/stremio-addons/guide/external-players/>
- Infuse features and pricing: <https://firecore.com/infuse>
- Infuse audio limits: <https://support.firecore.com/hc/en-us/articles/217735707-Audio-Options-Capabilities>
- VLC: <https://www.videolan.org/vlc/>

---

*Use this setup only for content you have the right to access. Laws on streaming and
downloading differ by country.*
