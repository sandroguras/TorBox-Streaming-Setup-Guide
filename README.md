# TorBox Streaming Setup Guide

**English** | [Русский](README.ru.md)

> **Status:** Apple TV 4K is documented from sources and has not been tested on a device yet. Other devices are placeholders.
> **Last checked:** app availability 2026-12-04, everything else 2026-12-03.
> Menu names are given as the apps show them. Items nobody has confirmed are collected in [Still to verify](#still-to-verify).

## Contents

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Part 1 – Shared setup (do once, works on every device)](#part-1--shared-setup-do-once-works-on-every-device)
  - [1.1 TorBox account and API key](#11-torbox-account-and-api-key)
  - [1.2 AIOStreams (the aggregator)](#12-aiostreams-the-aggregator)
  - [1.3 Choosing streams that play smoothly](#13-choosing-streams-that-play-smoothly)
  - [1.4 When the results look wrong](#14-when-the-results-look-wrong)
- [Part 2 – Apple TV 4K](#part-2--apple-tv-4k)
  - [2.1 Choose the app](#21-choose-the-app)
  - [2.2 Install Vidi and add the addons](#22-install-vidi-and-add-the-addons)
  - [2.3 Choose a player](#23-choose-a-player)
  - [2.4 Connect the external player and keep watch progress](#24-connect-the-external-player-and-keep-watch-progress)
  - [2.5 Apple TV system settings](#25-apple-tv-system-settings)
  - [2.6 Troubleshooting](#26-troubleshooting)
- [Part 3 – Other devices (to be added)](#part-3--other-devices-to-be-added)
  - [Nuvio on Android TV and Fire TV: starter notes](#nuvio-on-android-tv-and-fire-tv-starter-notes)
- [Reference](#reference)
  - [Fusion, if you already have it](#fusion-if-you-already-have-it)
  - [Stremio's own app and player on Apple TV](#stremios-own-app-and-player-on-apple-tv)
  - [Glossary](#glossary)
  - [Field notes from users](#field-notes-from-users)
  - [Still to verify](#still-to-verify)
  - [My configuration record](#my-configuration-record)
  - [Sources](#sources)

---

## Quick start

You need a TorBox plan (Essential or higher), an Apple TV 4K, and a phone or computer
for the web steps.

| # | Do this | Where | Details |
|---|---|---|---|
| 1 | Subscribe to TorBox and copy the API key | torbox.app | [1.1](#11-torbox-account-and-api-key) |
| 2 | Configure AIOStreams with that key and copy the manifest URL | Browser | [1.2](#12-aiostreams-the-aggregator) |
| 3 | Buy and install Vidi | Apple TV App Store | [2.2](#22-install-vidi-and-add-the-addons) |
| 4 | Add two addons to Vidi: AIOStreams and a catalog addon | Vidi | [2.2](#22-install-vidi-and-add-the-addons) |
| 5 | Optional: install VLC or Infuse and set it as the external player | Apple TV | [2.3](#23-choose-a-player), [2.4](#24-connect-the-external-player-and-keep-watch-progress) |
| 6 | Turn on Match Frame Rate | Apple TV Settings | [2.5](#25-apple-tv-system-settings) |

---

## How it works

![Four boxes in a row: TorBox passes an API key to AIOStreams, which passes a manifest URL to Vidi, which passes a stream link to Infuse or VLC. The first two are shared across devices, the last two change per device.](images/01-architecture.webp)

| Layer | What we use | Device-specific? |
|---|---|---|
| Debrid service | TorBox | No – one account for everything |
| Aggregator addon | AIOStreams (ElfHosted public instance) | No – one manifest URL for everything |
| Front-end app | Vidi (Apple TV) | **Yes** |
| Video player | Vidi's own, or Infuse / VLC (Apple TV) | **Yes** |

Because the first two layers are shared, adding a new box or stick later only means
choosing a front-end app and a player for it, then pasting the same manifest URL.

---

## Part 1 – Shared setup (do once, works on every device)

Do this on a computer or phone browser. It is far easier than typing on a TV remote.

### 1.1 TorBox account and API key

1. Create an account at <https://torbox.app> and pick a plan.

   | Plan | Price (checked 2026-12-03) | Download slots | Usenet | Notes |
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
| Used in this guide | **Yes** | No; see [Nuvio starter notes](#nuvio-on-android-tv-and-fire-tv-starter-notes) |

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

- Rate limits apply.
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

A template supplies **streams only, no catalogs**. The app needs a separate catalog
addon; see [2.2](#22-install-vidi-and-add-the-addons).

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

## Part 2 – Apple TV 4K

![Six steps in order: buy Vidi in the App Store, add the AIOStreams manifest URL under Vidi Settings Manage Addons, add a catalog addon, install VLC or Infuse, choose the external player in Vidi, then set Match Frame Rate and Match Dynamic Range in tvOS.](images/03-apple-tv-steps.webp)

### 2.1 Choose the app

This guide uses **Vidi** as the app on Apple TV, because it is in the App Store today
and can hand playback to Infuse, VLC or Outplayer.

Apps that run Stremio addons keep getting removed from the App Store, and some come
back later. Apple gives no public reason; the usual explanation is that addon support
can be used to stream unlicensed content. Generic players such as Infuse and VLC are
not affected. Re-check this list before buying anything.

**How it was checked:** each App Store page was opened directly. A page that no longer
loads counts as not available. Availability can differ by country.

**Available now** (Vidi checked 2026-12-04, the rest 2026-12-03)

| App | Where | Price | Apple TV | Notes |
|---|---|---|---|---|
| **Vidi · Media Center** | [App Store](https://apps.apple.com/app/vidi-media-center/id6648776878) | $4.99 once in the US store, $5.99 in the Moldova store | tvOS 17+ | **Used in this guide.** One purchase covers iPhone, iPad and Apple TV. Supports a subset of the Stremio addon API. Last update September 2025 |
| **Flimra** | [App Store](https://apps.apple.com/us/app/id6757343464) | Free; $1.99/mo, $14.99/yr or $39.99 lifetime | tvOS 26.2+ | IPTV app that also lists Stremio addon support. Debrid and external players not mentioned |
| **Velo – Media Hub** | [App Store](https://apps.apple.com/app/id6749046147) | Free; Pro $1.99/mo or $9.99/yr | tvOS 18.2+ | Apple TV only. Stremio addons for catalogs and streams, internal player |
| **Project Exia** | TestFlight, via [projectexia.com](https://projectexia.com/guides/omni-alternative-apple-tv/) | Free; $9.99 "Lifetime" for addons | Yes | Beta software. Details come from the developer's own site |
| **Stremio** | Sideloaded IPA from stremio.com | Free | Yes | Needs re-signing; see [Stremio's own app](#stremios-own-app-and-player-on-apple-tv) |
| **NuvioTV** (unofficial port) | [GitHub](https://github.com/youngchris29-art/NuvioTV) | Free | Yes | Community port of Nuvio, not from the Nuvio team. Install method not checked |
| **Infuse / Swiftfin + server** | App Store | See [2.3](#23-choose-a-player) | Yes | Different route: a Jellyfin-compatible server exposes the AIOStreams library. Needs a paid or private instance, not the free public one |

**Not available now** (may return)

| App | Status | If already installed |
|---|---|---|
| **Fusion – Media Center** | App Store page not loading on 2026-12-03; reported pulled in August 2026 | Keeps working; see [Fusion, if you already have it](#fusion-if-you-already-have-it) |
| **Stremio Lite** | Removed January 2026; Stremio said it was waiting on Apple about a return | Keeps working |
| **Omni – Content Hub** | App Store page not loading; reported removed August 2026 | Keeps working |
| **Nuvio** | Reported removed from the App Store and TestFlight in July 2026. Never had an Apple TV app | n/a on Apple TV |
| **Dion – Media Center** | App Store page not loading; reported pulled in August 2026 | Keeps working |
| **KDTIVI** | App Store page not loading on 2026-12-03 | Keeps working |

Previously downloaded apps can sometimes be reinstalled from your App Store purchase
history even after removal.

### 2.2 Install Vidi and add the addons

**What Vidi can and cannot do**

- A fresh install is **empty**. Catalogs, search and streams all come from addons.
- It plays **HTTP streams only**. Debrid links from TorBox are HTTP, so this fits.
  Torrent-only (`infoHash`) streams, YouTube and external-URL streams are not supported.
- Live TV catalogs are not supported.
- Not every Stremio addon works. **AIOStreams has not been tested in Vidi for this guide.**

**Install**

1. On the Apple TV open the **App Store**, search for **Vidi**, and buy
   **Vidi · Media Center** (tvOS 17 or later).
2. Optional but useful: install Vidi on your iPhone or iPad too. It is the same
   purchase, and addons added there sync to the Apple TV through iCloud.

**Add the addons**

You need two:

| Addon | What it gives | Manifest URL |
|---|---|---|
| **AIOStreams** | The stream links from TorBox | Your private URL from [1.2](#12-aiostreams-the-aggregator) |
| **A catalog addon** | Home screen rows, search, posters, episode lists | Cinemeta, Stremio's official one: `https://v3-cinemeta.strem.io/manifest.json` |

Easiest way, on the iPhone or iPad:

1. In Vidi open **Settings → Manage Addons → Add Addon**.
2. Paste the manifest URL. When it resolves, tap **Add**.
3. Repeat for the second addon.
4. Open Vidi on the Apple TV. With iCloud enabled for Vidi, both addons appear there.

Directly on the Apple TV: same path, **Settings → Manage Addons → Add Addon**.

- Addons cannot be *configured* on tvOS. That is fine here, because the AIOStreams
  URL from 1.2 is already configured.
- To avoid typing a long URL with the remote: when a text field is focused, a nearby
  iPhone or iPad on the same Apple Account shows a keyboard notification. Tap it and
  **paste**. The **Apple TV Remote** in the iPhone Control Center does the same.

**Check that it works**

1. The home screen shows catalog rows and search finds titles.
2. Open a movie or episode. Stream lines from AIOStreams with TorBox links are listed.

If either fails, see [2.6](#26-troubleshooting).

### 2.3 Choose a player

![Decision tree: if you watch 4K Dolby Vision or Dolby Atmos releases, use Infuse Pro. Otherwise, if the app's built-in player stutters or crashes, use VLC. Otherwise stay on the built-in player.](images/04-player-choice.webp)

Vidi has its own player (KSPlayer by default, with a VLC engine as an option) and
can hand a stream to an external app instead. Start with the built-in player and
move to an external one only if you hit a problem.

| Player | Cost | Good | Not so good | Verdict |
|---|---|---|---|---|
| **Vidi built-in** | Included | Nothing to install, progress tracking is exact, listing claims HDR10, HDR10+, Dolby Vision and Dolby Atmos | Not tested for this guide. KSPlayer is the engine where audio track names went missing in Stremio, so check that | Try first |
| **Infuse** | Free tier. **Pro: $1.99/mo, $16.99/yr or $99.99 lifetime** (7-day trial) | Smoothest playback, Dolby Vision (profiles 5 and 8), Dolby Atmos (E-AC3 only), frame-rate matching, Trakt sync | Dolby Vision, high-resolution Dolby/DTS-HD audio and extra video formats are **Pro** features | Best quality. Keep it if you already pay for Pro |
| **VLC** | Free, open source, no purchases | Plays nearly every codec, runs on every Apple TV 4K | **No Dolby Vision and no Dolby Atmos** on Apple TV; plainer UI | **The simple free option.** Fine for 1080p and SDR / HDR10 |
| **Outplayer** | Free with optional purchase | mpv-based, good format support; supported by Vidi | Less common, fewer reports | Try if VLC falls short |

**Recommendation**

- **Want free and simple:** Vidi's own player, then **VLC** if it stutters.
- **Watch Dolby Vision or E-AC3 Atmos releases:** **Infuse Pro**. VLC cannot do either
  on Apple TV.
- A sensible combo: VLC as default, Infuse only for titles VLC handles badly.

**Audio on Apple TV, whichever player you use**

- Apple TV never passes Dolby TrueHD or DTS to a receiver as a raw bitstream.
- Infuse decodes TrueHD and DTS-HD to multichannel LPCM. TrueHD Atmos and DTS:X
  object data is not kept, so those play as ordinary surround.
- Atmos works from **E-AC3** tracks, which is what streaming-service releases carry.

### 2.4 Connect the external player and keep watch progress

1. Install the player (**VLC**, **Infuse** or **Outplayer**) from the App Store and
   **open it once** so tvOS registers it.
2. In Vidi open **Settings** and find the video player option. Choose the external
   player. *(The exact menu label is not confirmed.)*
3. Play a stream. Vidi should switch to the chosen player automatically.

**Watch progress**

- Vidi tracks progress itself and syncs it between your devices through iCloud.
- With an external player, Vidi's tracking is only **rough**: it cannot see exactly
  where you stopped.
- Vidi does not mention Trakt. If you want Trakt, connect it inside **Infuse**.

### 2.5 Apple TV system settings

**Video**

- **Settings → Video and Audio → Match Content**
  - **Match Frame Rate: On** (most important: stops 24 fps judder)
  - **Match Dynamic Range: On**
- **Settings → Video and Audio → Format:** choose **4K SDR** as the base format so
  HDR only switches on for HDR content.

**Audio**

- **Settings → Video and Audio → Audio Format → Change Format: Off**
- Leave **Dolby Atmos** enabled if the option is shown.
- Check that your soundbar or receiver reports Atmos on an E-AC3 Atmos title.
  Multichannel PCM is the expected result for decoded TrueHD and DTS-HD.

**Network**

- Use **Ethernet** if possible. On Wi-Fi use the 5 GHz or 6 GHz band.
- What matters is sustained speed from TorBox, not only your internet plan's speed.

### 2.6 Troubleshooting

**Setup**

| Symptom | Likely cause | Fix |
|---|---|---|
| Vidi home screen is empty, search finds nothing | No catalog addon | Add Cinemeta or another catalog addon (2.2) |
| Addon will not add, or only **Configure** is offered | URL is not a configured manifest, or the addon uses parts of the API Vidi lacks | Use the full URL ending in `manifest.json`; add it on iPhone or iPad instead |
| Addon added on the phone does not show on Apple TV | iCloud off for Vidi, or different Apple Account | Enable iCloud for Vidi on both devices; add it on the TV directly |
| Titles open but no streams are listed | Wrong or expired API key, plan lapsed, addon timeout, rate limit, or an incompatibility between AIOStreams and Vidi | Check the TorBox plan; re-paste the key in AIOStreams → Services; wait and retry; reduce the number of addons. If it still fails, try another app from [2.1](#21-choose-the-app) |
| Stream list is slow | Too many addons or long timeouts | Keep 2–3 addons; lower their **Timeout** |
| AIOStreams config page appears empty | Not signed in | Sign in with UUID + password |

**Playback**

| Symptom | Likely cause | Fix |
|---|---|---|
| Stutter or crash in the built-in player | Player limits | Switch to an external player (2.3 / 2.4) |
| Stutter in **every** player | Throughput, server congestion, buffering or decoding bottleneck | Pick a smaller file first ([1.3](#13-choosing-streams-that-play-smoothly)) |
| Regular micro-judder on pans | Frame rate mismatch | Turn on **Match Frame Rate** (2.5) |
| Long buffering before start | Stream not cached on TorBox | Choose results marked as cached; in AIOStreams filters, exclude or push down uncached |
| No sound, or video without audio | Audio format not supported by the player or its tier | Infuse free lacks high-resolution Dolby/DTS-HD → use Pro or VLC, or pick an AAC / plain Dolby Digital release |
| Washed-out or odd colours in VLC | Dolby Vision file; VLC has no Dolby Vision | Use Infuse Pro for that title, or pick an SDR / HDR10 release |
| Audio tracks have no names | Player does not show track titles | Try another player; pick a release with one audio track |
| External player does not open | Player never launched, or not selected | Open the player app once; re-select it in Vidi's settings |
| Resume point is off after external playback | Vidi's external tracking is approximate | Use the built-in player, or rely on the external player's own resume |

---

## Part 3 – Other devices (to be added)

Part 1 stays the same for all of these. Only the front-end app and the player change.

| Device | Front-end app | Player | Status |
|---|---|---|---|
| Apple TV 4K | Vidi | Built-in / Infuse / VLC | Documented; device test pending |
| Amazon Fire TV Stick / Cube | Nuvio (candidate) | ExoPlayer / mpv | Starter notes only |
| Google TV / Chromecast with Google TV | Nuvio (candidate) | ExoPlayer / mpv | Starter notes only |
| Nvidia Shield / other Android TV | Nuvio (candidate) | ExoPlayer / mpv | Starter notes only |
| Roku | _TBD_ | _TBD_ | To do |
| Smart TV built-in (Samsung Tizen / LG webOS) | _TBD_ | _TBD_ | To do |
| iPhone / iPad | Vidi | _TBD_ | To do |
| Mac / Windows PC | _TBD_ | _TBD_ | To do |

Starting pointers (from ElfHosted's external-player guide, to confirm when we get there):

- **Android TV / Fire TV / Google TV:** Stremio has official apps; in the TV app the
  path is Settings → Playback → Default player → External player. Free players:
  Just Player, MX Player, VLC.
- **iPhone / iPad:** Infuse, Outplayer, VLC or VidHub.
- **Windows:** VLC.

### Nuvio on Android TV and Fire TV: starter notes

Collected from Nuvio's community wiki and user reports. Not a tested walkthrough yet.

**What it is**

- A free, open-source app that runs Stremio addons on Android phones, Android TV and
  Fire TV. There is no Apple TV version.
- **Players:** a custom build of ExoPlayer by default, with mpv (libmpv, beta) as an
  alternative. The *Playback Engine* setting offers ExoPlayer, Libmpv or Auto, and
  playback can also be passed to an external app such as VLC or MX Player.

**Simplest route: reuse this guide's addon**

Add the same AIOStreams manifest URL from [1.2](#12-aiostreams-the-aggregator). It
already contains the TorBox key, so nothing else is needed and the native
integration stays unused.

**Alternative: Nuvio's native TorBox integration**

1. In Nuvio open **Settings → Integrations → Connected Services**.
2. Under **Accounts** choose **Torbox** and finish the authorization in the browser
   until the status shows **Connected**.
3. Turn on **Resolve playable links**.
4. Under **Link Preparation** turn on **Prepare links**; the wiki suggests preparing 2.
5. Install a scraper addon configured **without any debrid key**, in P2P mode. For
   Torrentio: open its configure page, leave every debrid field empty, and install
   that URL.
6. Set your filters under **Result Management** (limits, sort order, size, and
   preferred / required / excluded resolutions, audio tags and languages).

**Things to know**

- The public ElfHosted AIOStreams instance does not serve P2P results, so the
  manifest URL from this guide cannot feed the native integration. A keyless copy
  from another AIOStreams instance, or Torrentio, is needed for that.
- You can keep both a keyed addon and a keyless one installed. Only the keyless one
  goes through the native integration, and the two will show overlapping results.
- **Status is unclear:** a May 2026 report says Nuvio announced the end of direct
  debrid integration for future releases, while the community wiki still documents
  it. Check your version before relying on it.
- User reports put the practical gain at a few seconds of loading time.

**Template for a new device.** Copy this block into a new "Part" and fill it in,
following the same six sections as Part 2.

```markdown
## Part N – <Device name>

- **Status:** not started / in progress / done
- **OS version:**

### N.1 Choose the app            (what is available, where, cost)
### N.2 Install the app and add the addons
### N.3 Choose a player           (built-in or external, which one)
### N.4 Connect the external player and keep watch progress
### N.5 System settings           (frame-rate matching, resolution, audio output)
### N.6 Troubleshooting           (device-specific items only)
```

---

## Reference

### Fusion, if you already have it

Fusion – Media Center was the app this guide first used. Its App Store page stopped
loading (see [2.1](#21-choose-the-app)), but an installed copy keeps working. It
needs tvOS 26 or later.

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

Why this guide does not use Stremio itself on Apple TV.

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

| Report | Platform | What happens |
|---|---|---|
| [stremio-bugs #2111](https://github.com/Stremio/stremio-bugs/issues/2111) | Apple TV 4K (2022), tvOS 26.2, Stremio 1.3.4 | Audio track cannot be switched to another language at all |
| [stremio-bugs #1776](https://github.com/Stremio/stremio-bugs/issues/1776) | Apple TV 4K (3rd gen), tvOS 26 | Frequent crashes and buffering in the internal player; Dolby Vision Profile 7 files can show a blank screen or wrong colours |
| [stremio-bugs #2946](https://github.com/Stremio/stremio-bugs/issues/2946) | Samsung TV (not Apple TV) | Audio tracks missing and labels not matching the actual audio |

**What to do about it**

- Use an app from [2.1](#21-choose-the-app) with an external player such as Infuse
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

Nothing in this guide has been run on a device yet. These are the specific gaps.

On the Apple TV:

- [ ] Does AIOStreams add and return streams in Vidi?
- [ ] Does Cinemeta work in Vidi as the catalog addon?
- [ ] Exact menu label for choosing the external player in Vidi.
- [ ] Does Vidi's built-in player show audio track names?
- [ ] Do Infuse and VLC show audio track names for the same file?
- [ ] Does VLC handle our typical 4K files without stutter?
- [ ] Stremio on Apple TV: reproduce the missing audio track names and note the Stremio version.
- [ ] Is Fusion still downloadable in our region's App Store?

From sources:

- [ ] Is Nuvio's native debrid integration still present in current releases?
- [ ] Which languages Nuvio's Result Management filters offer (a user did not find Russian).
- [ ] Dolby Vision Profile 7 in Infuse: no source found yet for how it behaves.
- [ ] VLC's lack of Dolby Vision and Atmos on Apple TV rests on sources that are a few years old.
- [ ] Current Infuse Pro price in our App Store region.
- [ ] How Project Exia and NuvioTV install in practice.
- [ ] Which AIOStreams source addons give the best results with TorBox on the public instance.
- [ ] Is the public instance enough, or do we hit rate limits in daily use?

### My configuration record

> This file is public. **Do not write the API key, password, UUID or manifest URL
> here.** Keep them in a password manager and note only where they live.

| Item | Value |
|---|---|
| TorBox plan | |
| TorBox renewal date | |
| TorBox API key | _stored in:_ |
| AIOStreams instance | `https://aiostreams.elfhosted.com` |
| AIOStreams UUID | _stored in:_ |
| AIOStreams password | _stored in:_ |
| Manifest URL | _stored in:_ |
| Template used (if any) | |
| Source addons enabled | |
| Formatter | |
| Preferred resolutions | |
| Preferred languages | |
| Size / quality exclusions | |
| Apple TV model and tvOS version | |
| App and version on Apple TV | |
| Catalog addon | |
| Default player on Apple TV | |

### Sources

TorBox and AIOStreams

- TorBox pricing: <https://torbox.app/pricing>
- TorBox API authentication: <https://api-docs.torbox.app/docs/authentication>
- TorBox with Stremio-style addons: <https://docs.elfhosted.com/guides/media/torbox-stremio-addon/>
- AIOStreams setup guide (ElfHosted): <https://docs.elfhosted.com/stremio-addons/guide/aiostreams-setup/>
- AIOStreams official docs: <https://aiostreams.org/configuration/setup/>

Apple TV apps

- Vidi on the App Store: <https://apps.apple.com/app/vidi-media-center/id6648776878>
- Vidi, adding addons: <https://vidi.plomo.se/manual/add-addon.html>
- Vidi, supported addon features: <https://vidi.plomo.se/addons.html>
- Reported App Store removals: <https://forums.macrumors.com/threads/apple-removes-multiple-media-apps-from-the-app-store.2486586/>
- Stremio on Apple TV, availability: <https://docs.elfhosted.com/guides/media/stremio-on-apple-tv/>
- Stremio bug tracker: <https://github.com/Stremio/stremio-bugs/issues>
- Fusion community guide: <https://guide.betterer.cc/>

Nuvio

- Nuvio community wiki, debrid integration: <https://nuvio.wiki/integrations/debrid>
- Nuvio community wiki, addons: <https://github.com/haaihond/Nuvio-Wiki/blob/main/docs/integrations/addons.md>
- Nuvio community wiki, player settings: <https://github.com/haaihond/Nuvio-Wiki/blob/main/docs/settings/player.md>
- Report on the integration's status: <https://troypoint.com/nuvio-adds-direct-debrid-integration/>

Players

- Infuse features and pricing: <https://firecore.com/infuse>
- Infuse audio limits (Firecore): <https://support.firecore.com/hc/en-us/articles/217735707-Audio-Options-Capabilities>
- VLC for Apple TV: <https://www.videolan.org/vlc/download-appletv.html>
- External players overview: <https://docs.elfhosted.com/stremio-addons/guide/external-players/>

---

*Use this setup only for content you have the right to access. Laws on streaming and
downloading differ by country.*
