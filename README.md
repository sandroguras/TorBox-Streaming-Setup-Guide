# TorBox Streaming Setup Guide

**English** | [Русский](README.ru.md)

> Documentation reviewed (not device-tested): 2026-12-03
> Status: Apple TV 4K documented; device testing pending. Other devices: placeholders (see [Part 3](#part-3--other-devices-to-be-added)).
> Images live in the `images/` folder next to this file. Keep the two together.

## Contents

- [How the pieces fit together](#how-the-pieces-fit-together)
- [Part 1 – Shared setup (do once, works on every device)](#part-1--shared-setup-do-once-works-on-every-device)
  - [1.1 TorBox account and API key](#11-torbox-account-and-api-key)
  - [1.2 AIOStreams (the aggregator)](#12-aiostreams-the-aggregator)
- [Part 2 – Apple TV 4K](#part-2--apple-tv-4k)
  - [2.1 Install Fusion](#21-install-fusion)
  - [2.2 Add AIOStreams to Fusion](#22-add-aiostreams-to-fusion)
  - [2.3 Pick a player](#23-pick-a-player)
  - [2.4 Hand playback off to the external player](#24-hand-playback-off-to-the-external-player)
  - [2.5 Apple TV system settings](#25-apple-tv-system-settings)
  - [2.6 Troubleshooting](#26-troubleshooting)
  - [2.7 Stremio's own app and player on Apple TV](#27-stremios-own-app-and-player-on-apple-tv)
  - [2.8 App availability on Apple TV](#28-app-availability-on-apple-tv)
- [Part 3 – Other devices (to be added)](#part-3--other-devices-to-be-added)
- [Appendix A – My configuration record](#appendix-a--my-configuration-record)
- [Appendix B – Glossary](#appendix-b--glossary)
- [Appendix C – Open questions / to verify](#appendix-c--open-questions--to-verify)
- [Appendix D – Sources](#appendix-d--sources)

---

## How the pieces fit together

![Four boxes in a row: TorBox passes an API key to AIOStreams, which passes a manifest URL to Fusion, which passes a stream link to Infuse or VLC. The first two are shared across devices, the last two change per device.](images/01-architecture.webp)

| Layer | What we use | Device-specific? |
|---|---|---|
| Debrid service | TorBox | No – one account for everything |
| Aggregator addon | AIOStreams (ElfHosted public instance) | No – one manifest URL for everything |
| Front-end app | Fusion (Apple TV) | **Yes** |
| Video player | Infuse / VLC (Apple TV) | **Yes** |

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
   | **Essential** | $3/mo or $33/yr | 3 | No | **Minimum for this integration** |
   | Standard | $5/mo or $55/yr | 5 | No | More simultaneous downloads |
   | Pro | $10/mo or $110/yr | 10 | Yes | Only plan with Usenet |

   Prices move with promotions, so confirm on <https://torbox.app/pricing>.
2. Open **Settings** → **Account** (<https://torbox.app/settings>) and scroll to **API Key**.
3. Click **Copy API Key**.

   ![TorBox account settings showing the API Key section, with the key obscured](https://troypointinsider.com/uploads/default/optimized/3X/8/4/84ba6c3436f84b90a237638939f3b8b46291d182_2_441x500.jpeg)

   *Community screenshot: [TROYPOINT Insider](https://troypointinsider.com/t/how-to-setup-torbox-in-kodi-stremio-apks/147402?page=4). Older interface; scroll to API Key in the current Account tab. Requires internet to display.*

> **Treat the API key like a password.** It gives full access to the account.
> If it ever leaks, use **Get New API Key** on the same page, then update AIOStreams.

TorBox no longer has its own Stremio-style addon. For this Stremio-compatible workflow, it goes through an addon
that supports it, which is what AIOStreams is for.

### 1.2 AIOStreams (the aggregator)

Configure page: <https://aiostreams.elfhosted.com/stremio/configure>

AIOStreams asks several source addons for streams at once, then filters, sorts and
formats the results into a single list.

![The six sections of the AIOStreams configure page in order: About, Services, Addons and Marketplace, Filters, Formatter, Save and Install, with the action to take in each.](images/02-aiostreams-steps.webp)

**Before starting, prepare:**

- Your TorBox API key (from 1.1).
- A password you do not use anywhere else. AIOStreams encrypts the config with it and
  **there is no reset** if it is lost.

**Limits of this public instance** (shared and free):

- Rate limits apply.
- Only debrid and Usenet streams are served.
- Torrentio, AnimeKitsu and torrent catalogs are disabled.
- Cap on the number of addons.

If those limits get in the way, the options are a paid private ElfHosted instance,
another community instance, or self-hosting. Configuration options may vary by instance and version.

#### Interface reference

No screenshots are embedded here because the interface changes often. For pictures
of the configure page, see these community walkthroughs (they may show older versions):

- [Corelab Stremio setup guide](https://corelab.tech/stremio-setup-guide/) – the ElfHosted AIOStreams landing page.
- [Stremio Perfect Setup, AIOStreams step](https://luckynumb3rs.github.io/stremio-perfect-setup/guide/3-AIOStreams-Setup/) – the template wizard, including service selection. Select only the services you actually use.

For the current controls, open the [live configure page](https://aiostreams.elfhosted.com/stremio/configure) and go to **Services**.

#### Step by step

1. **Open the configure page.** It lands on **About** with a **Get started** card.
   - **Browse setups** = start from a ready-made template (shorter path; Tam-Taro's
     templates are the best known). It asks a few questions such as services and
     languages and fills in the rest.
   - **Start setup** = build it manually using the steps below.
2. **Services** → switch on **TorBox** → click **Configure** (or the gear icon) → paste the API key and save the service settings.
3. **Addons → Marketplace** → add **two or three** source addons, not more.
   More addons means slower results and more duplicates. AIOStreams waits for every
   addon to answer or hit its **Timeout**, so one slow addon delays the whole list.
4. **Filters** – set these three first:
   - **Resolution:** put 2160p or 1080p at the top of *Preferred Resolutions*.
     Avoid *Required Resolutions* unless you want titles without that resolution
     to show nothing at all.
   - **Language:** prefer your languages so they rank first.
   - **Result Limits:** cap results per resolution to keep the list readable.
   - *Regex* and *Stream Expression* tabs are advanced; templates fill them in.
   - If using the current official template, prepare a TMDB API key when requested and select your TorBox tier. The template supplies streams, not catalogs; the front end must provide compatible catalogs/metadata.
5. **Formatter** – controls what each stream line shows (resolution, size, source,
   codec, language). Options include Prism, Tamtaro, Google Drive, Minimalistic,
   Torrentio, Torbox and Custom. Pick one where **file size and codec are visible**;
   that matters for avoiding stutter (see [2.6](#26-troubleshooting)).
6. **Save & Install**
   1. Enter the password, confirm, select **Create**.
   2. **Store the UUID and password in a password manager**; record only a reference in [Appendix A](#appendix-a--my-configuration-record).
      Both are needed to edit the config later.
   3. Choose **Direct Manifest URL** on the Stremio page (older versions: **Copy install link** or **Copy URL**). This is the **manifest URL**: it contains the
      UUID and ends in `manifest.json`. Keep it private.

#### Changing the config later

1. Open the configure page, sign in with **UUID + password**.
   (Until you sign in the page looks blank. Nothing is lost.)
2. Make changes → **Save & Install** → **Save**.
3. Most changes apply immediately on every device. A reinstall in the app is only
   needed in a few cases, such as renaming or reordering catalogs or adding the first
   addon of a new type.

Tip: export a backup from **Save & Install** before applying a template update.

---

## Part 2 – Apple TV 4K

![Six steps in order: install Fusion from the App Store, paste the manifest URL under Fusion Settings Addons, install VLC or Infuse, choose the external player under Fusion Settings Video Player, turn on Sync After External Playback, then set Match Frame Rate and Match Dynamic Range in tvOS.](images/03-apple-tv-steps.webp)

### 2.1 Install Fusion

- **App:** *Fusion – Media Center* (free, App Store, developer listed as Marian Marian).

> **Availability warning (2026-12-03):** Fusion's App Store page no longer loads, so new
> downloads may be blocked. If you cannot find it, see
> [2.8 App availability](#28-app-availability-on-apple-tv) for apps that are available now.

- **Requires tvOS 26 or later.** Every Apple TV 4K generation can run tvOS 26.
  Update first: Settings → System → Software Updates.

1. Open the **App Store** on the Apple TV.
2. Search for **Fusion** and select **Fusion – Media Center**.
3. **Get** → **Open**.

Fusion also exists for iPhone, iPad and Mac and syncs watch history and tracking
across them through iCloud, so installing it on a phone as well is worthwhile.

A community-made Fusion guide with more detail on the app itself:
<https://guide.betterer.cc/>

### 2.2 Add AIOStreams to Fusion

1. In Fusion go to **Settings → Addons**.
2. Paste the manifest URL from step 1.2 and select **Add**.
3. **AIOStreams** should now appear under **Installed Addons**.
4. Open any movie or episode. TorBox links should be listed.

**Getting a very long URL onto the TV without typing it:**

- When a text field is focused on Apple TV, a nearby iPhone/iPad signed into the same
  Apple Account shows a keyboard notification. Tap it and **paste** from the phone.
- Or use the **Apple TV Remote** in the iPhone Control Center, which also gives a
  keyboard with paste.

### 2.3 Pick a player

![Decision tree: if you watch 4K Dolby Vision or Dolby Atmos releases, use Infuse Pro. Otherwise, if Fusion's built-in player stutters or crashes, use VLC. Otherwise stay on the built-in player.](images/04-player-choice.webp)

Fusion has a built-in player (built on FFmpeg and AVFoundation, still under active
development) and can hand a stream off to an external one. The built-in player is
the known weak point: App Store reviews report streams and the app crashing
mid-playback, and the community guide says it lacks some premium codecs.

| Player | Cost | Good | Not so good | Verdict |
|---|---|---|---|---|
| **Fusion built-in** | Free | Nothing to install, progress tracking just works | Stutter/crash reports, missing some premium codecs | Try first after each Fusion update; it is improving |
| **Infuse** | Free tier. **Pro: $1.99/mo, $16.99/yr or $99.99 lifetime** (7-day trial) | Smoothest playback, Dolby Vision (profiles 5 and 8), Dolby Atmos (E-AC3 only), frame-rate matching, Trakt sync | Dolby Vision, high-resolution Dolby/DTS-HD audio and extra video formats are **Pro** features | Best quality. Keep it if you already pay for Pro |
| **VLC** | Free, open source, no purchases | Plays nearly every codec, runs on every Apple TV 4K | **No Dolby Vision and no Dolby Atmos** on Apple TV; plainer UI | **The simple free option.** Fine for 1080p and SDR / HDR10 |
| **Outplayer** | Free with optional purchase | mpv-based, good format support | Not confirmed as a Fusion hand-off target | Try if VLC falls short |
| **VidHub** | Free with optional purchase | Good format support | Not confirmed as a Fusion hand-off target | Alternative |

**Recommendation**

- **Want free and simple:** install **VLC** and set it as Fusion's external player.
- **Watch supported Dolby Vision / E-AC3 Atmos content:** stay on **Infuse Pro**. VLC cannot do
  either on Apple TV.
- A sensible combo: VLC as default, and fall back to Infuse only for titles VLC
  handles badly.

Audio note: Apple TV never passes Dolby TrueHD or DTS to a receiver as a raw
bitstream, whichever player is used. Infuse can decode TrueHD and DTS-HD to multichannel LPCM; TrueHD Atmos and DTS:X object metadata are not preserved. Dolby Vision Profile 7 does not get full disc Dolby Vision playback; HDR fallback depends on the file.

### 2.4 Hand playback off to the external player

1. Install the player (**VLC** or **Infuse**) from the App Store and **open it once**
   so tvOS registers it.
2. In Fusion open **Settings → Video Player**.
3. Choose the external player. Fusion lets the player be chosen **per media type**,
   so it can differ for movies and series.
4. Turn on **Sync After External Playback** so Fusion updates watch progress when
   you come back from the other app. It should be with the tracking options under
   **Settings → Progress**; the exact location is not confirmed.
5. Play a stream. Fusion should switch to the chosen player automatically.

> Fusion's App Store listing names Infuse and VLC as hand-off targets. The community
> guide only documents Infuse, so check that VLC appears in the list on tvOS.

**Tracking with an external player**

- Storage mode for progress: **Settings → Progress**.
- Trakt: **Settings → Accounts → Trakt → Connect to Trakt**, then
  **Settings → Progress → Trakt** for *Scrobble Playback* and *Sync Now*.
- If progress looks wrong: switch to **Local**, play one thing, switch back and
  sync again.
- Infuse also supports Trakt on its own side.

### 2.5 Apple TV system settings

These reduce judder regardless of player.

- **Settings → Video and Audio → Match Content**
  - **Match Frame Rate: On** (most important: stops 24 fps judder)
  - **Match Dynamic Range: On**
- **Settings → Video and Audio → Format:** choose **4K SDR** as the base format so
  HDR only switches on for HDR content.
- **Network:** use **Ethernet** if possible. On Wi-Fi use the 5 GHz or 6 GHz band.

### 2.6 Troubleshooting

![Bar chart of typical file sizes for a two-hour film: 1080p WEB-DL 4 to 10 GB, low stutter risk; 4K WEB-DL 10 to 25 GB, low risk; 4K BluRay encode 20 to 40 GB, medium risk; 4K REMUX 50 to 80 GB, high risk.](images/05-file-size-guide.webp)

The sizes in the chart are illustrative, not measured data. The risk labels assume a constrained connection and are not inherent to the file type. A wired connection can handle large files if the actual service throughput and player keep up.

| Two-hour file size | Average bitrate (decimal GB) |
|---|---:|
| 10 GB | 11.1 Mbps |
| 25 GB | 27.8 Mbps |
| 40 GB | 44.4 Mbps |
| 80 GB | 88.9 Mbps |

Actual peak bitrate can be considerably higher. Test sustained throughput from TorBox, not just your ISP speed, and leave headroom. For Apple TV audio, start with Settings → Video and Audio → Audio Format → Change Format Off, and Dolby Atmos enabled if available. Verify the soundbar reports Atmos for E-AC3 Atmos material; multichannel PCM is expected for decoded TrueHD/DTS-HD.

| Symptom | Likely cause | Fix |
|---|---|---|
| Stutter or crash in Fusion's own player | Built-in player limits | Use an external player (2.3 / 2.4) |
| Stutter in **every** player | Throughput, server congestion, buffering or decoding bottleneck | Test a smaller file first. REMUX is fine if throughput and decoding keep up |
| Regular micro-judder on pans | Frame rate mismatch | Turn on **Match Frame Rate** (2.5) |
| Long buffering before start | Stream not cached on TorBox | Choose results marked as cached; in AIOStreams filters, exclude or push down uncached |
| No sound, or video without audio | Audio format not supported by the player/tier | Infuse free lacks high-resolution Dolby/DTS-HD → use Pro or VLC, or pick an AAC / plain Dolby Digital release |
| Washed-out or odd colours in VLC | Dolby Vision file; VLC has no Dolby Vision | Use Infuse Pro for that title, or pick an SDR / HDR10 release |
| No streams listed at all | Wrong/expired API key, plan lapsed, addon timeout, rate limit | Check TorBox plan; re-paste key in AIOStreams → Services; wait and retry; reduce number of addons |
| Stream list is slow | Too many addons or long timeouts | Keep 2–3 addons; lower their **Timeout** |
| Config page appears empty | Not signed in | Sign in with UUID + password |
| External player does not open | Player never launched, or not selected | Open the player app once; re-select it in Fusion → Settings → Video Player |
| Watched marks missing after external playback | Sync option off | Turn on **Sync After External Playback**; connect Trakt |

**To stop high-bitrate files appearing at all:** in AIOStreams → **Filters**, add a
maximum size per resolution, or exclude the REMUX quality. Changes apply to every
device at once.

### 2.7 Stremio's own app and player on Apple TV

Why this guide uses Fusion with an external player instead of Stremio itself.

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
> confirmed. Record the Stremio version and a screenshot in
> [Appendix C](#appendix-c--open-questions--to-verify) when reproducing it.

**Related problems that are publicly reported**

| Report | Platform | What happens |
|---|---|---|
| [stremio-bugs #2111](https://github.com/Stremio/stremio-bugs/issues/2111) | Apple TV 4K (2022), tvOS 26.2, Stremio 1.3.4 | Audio track cannot be switched to another language at all |
| [stremio-bugs #1776](https://github.com/Stremio/stremio-bugs/issues/1776) | Apple TV 4K (3rd gen), tvOS 26 | Frequent crashes and buffering in the internal player; Dolby Vision Profile 7 files can show a blank screen or wrong colours |
| [stremio-bugs #2946](https://github.com/Stremio/stremio-bugs/issues/2946) | Samsung TV (not Apple TV) | Audio tracks missing and labels not matching the actual audio |

**What to do about it**

- Use the setup in this guide: Fusion hands playback to **Infuse** or **VLC**, which
  have their own audio track menus. Check on the device that they show track names
  for the same file.
- If you stay on Stremio, set an external player there too. Stremio Lite's version
  history mentions VLC as an external player.
- Choose releases with a single audio track when possible. A formatter in AIOStreams
  that shows audio details in the stream line helps you pick before playing.

### 2.8 App availability on Apple TV

Apps that run Stremio addons keep getting removed from the App Store, and some come
back later. Apple gives no public reason; the usual explanation is that addon support
can be used to stream unlicensed content. Generic players such as Infuse and VLC are
not affected.

**Last checked: 2026-12-03.** Method: each App Store page was opened directly (US
storefront). A page that no longer loads is counted as not available. Availability
can differ by country, so confirm on your own device and update the date when you
re-check.

**Available now**

| App | Where | Price | Apple TV | Notes |
|---|---|---|---|---|
| **Vidi · Media Center** | [App Store](https://apps.apple.com/app/vidi-media-center/id6648776878) | $4.99 once | tvOS 17+ | Closest replacement for Fusion: hands off to Infuse, VLC or Outplayer. Supports only a subset of the Stremio addon API, so test AIOStreams. Last update September 2025 |
| **Flimra** | [App Store](https://apps.apple.com/us/app/id6757343464) | Free; $1.99/mo, $14.99/yr or $39.99 lifetime | tvOS 26.2+ | IPTV app that also lists Stremio addon support. Debrid and external players not mentioned |
| **Velo – Media Hub** | [App Store](https://apps.apple.com/app/id6749046147) | Free; Pro $1.99/mo or $9.99/yr | tvOS 18.2+ | Apple TV only. Stremio addons for catalogs and streams, internal player |
| **Project Exia** | TestFlight, via [projectexia.com](https://projectexia.com/guides/omni-alternative-apple-tv/) | Free; $9.99 "Lifetime" for addons | Yes | Beta software. Details come from the developer's own site |
| **Stremio** | Sideloaded IPA from stremio.com | Free | Yes | Needs re-signing; see [2.7](#27-stremios-own-app-and-player-on-apple-tv) |
| **NuvioTV** (unofficial port) | [GitHub](https://github.com/youngchris29-art/NuvioTV) | Free | Yes | Community port of Nuvio, not from the Nuvio team. Install method not checked |
| **Infuse / Swiftfin + server** | App Store | See [2.3](#23-pick-a-player) | Yes | Different route: a Jellyfin-compatible server exposes the AIOStreams library. Needs a paid or private instance, not the free public one |

**Not available now** (may return)

| App | Status | If already installed |
|---|---|---|
| **Fusion – Media Center** | App Store page not loading on 2026-12-03; reported pulled in August 2026. TestFlight builds are mentioned by the community guide, join link not found | Keeps working, no App Store updates |
| **Stremio Lite** | Removed January 2026; Stremio said it was waiting on Apple about a return | Keeps working |
| **Omni – Content Hub** | App Store page not loading; reported removed August 2026 | Keeps working |
| **Nuvio** | Reported removed from the App Store and TestFlight in July 2026. Never had an Apple TV app | n/a on Apple TV |
| **Dion – Media Center** | App Store page not loading; reported pulled in August 2026 | Keeps working |
| **KDTIVI** | App Store page not loading on 2026-12-03 | Keeps working |

**What this means for this guide**

- If Fusion is already on your Apple TV, everything in Part 2 still applies.
- If you cannot download Fusion, use **Vidi** with the same manifest URL and the same
  external player idea, or one of the other apps above.
- Previously downloaded apps can sometimes be reinstalled from your App Store
  purchase history even after removal.

---

## Part 3 – Other devices (to be added)

Part 1 stays the same for all of these. Only the front-end app and the player change.

### Template for a new device

Copy this block and fill it in.

```markdown
### <Device name>

![Setup order for <device>](images/<nn>-<device>-steps.png)

- **Status:** not started / in progress / done
- **OS version:**
- **Front-end app:**            (where to get it, cost)
- **Player:**                   (built-in or external, which one)
- **Install steps:**
  1.
  2.
- **How to add the manifest URL:**
- **External player setting path:**
- **Progress / tracking with external player:**
- **Recommended system settings:**  (frame-rate matching, resolution, audio passthrough)
- **Known issues / quirks:**
- **Notes:**
```

### Planned devices

| Device | Front-end app | Player | Status |
|---|---|---|---|
| Apple TV 4K | Fusion | Infuse / VLC | Documented; testing pending |
| Amazon Fire TV Stick / Cube | _TBD_ | _TBD_ | To do |
| Google TV / Chromecast with Google TV | _TBD_ | _TBD_ | To do |
| Nvidia Shield / other Android TV | _TBD_ | _TBD_ | To do |
| Roku | _TBD_ | _TBD_ | To do |
| Smart TV built-in (Samsung Tizen / LG webOS) | _TBD_ | _TBD_ | To do |
| iPhone / iPad | Fusion | _TBD_ | To do |
| Mac / Windows PC | _TBD_ | _TBD_ | To do |

Starting pointers for later (from ElfHosted's external-player guide, to confirm when
we get there):

- **Android TV / Fire TV / Google TV:** Stremio has official apps; in the TV app the
  path is Settings → Playback → Default player → External player. Free players:
  Just Player, MX Player, VLC.
- **iPhone / iPad:** Infuse, Outplayer, VLC or VidHub.
- **Windows:** VLC.

### Amazon Fire TV

_To be added._

### Google TV / Android TV

_To be added._

### Roku

_To be added._

### Smart TV built-in apps

_To be added._

### Phones, tablets, computers

_To be added._

---

## Appendix A – My configuration record

> Do **not** store the API key or password in a file that gets shared or synced
> publicly. Use a password manager and just note here where they live.

| Item | Value |
|---|---|
| TorBox plan | |
| TorBox renewal date | |
| TorBox API key | _stored in:_ |
| AIOStreams instance | `https://aiostreams.elfhosted.com` |
| AIOStreams UUID | |
| AIOStreams password | _stored in:_ |
| Manifest URL | _stored in:_ |
| Template used (if any) | |
| Source addons enabled | |
| Formatter | |
| Preferred resolutions | |
| Preferred languages | |
| Size / quality exclusions | |
| Apple TV model and tvOS version | |
| Fusion version | |
| Default player on Apple TV | |

---

## Appendix B – Glossary

- **Debrid service** – a paid service that fetches and caches files on its own
  servers and gives you a fast direct link. TorBox is one.
- **Cached** – already stored on the debrid service, avoiding a new download; playback still depends on network and player.
- **Addon** – a small web service that supplies catalogs or stream links to a
  Stremio-compatible app.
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

---

## Appendix C – Open questions / to verify

Reported in the original guide; TorBox pricing and Infuse format limitations independently checked in this revision:

- [x] Fusion's player setting lives under **Settings → Video Player**.
- [x] Fusion has a **Sync After External Playback** option for progress.
- [x] TorBox prices.
- [ ] Confirm current regional Infuse Pro pricing in the App Store.
- [ ] Confirm VLC HDR/audio behavior on the installed tvOS version.
- [ ] Dolby Vision Profile 7 behaviour in Infuse: the cited Firecore audio article does not cover it. Find a source or test.
- [ ] Check that the one remaining remote screenshot (TROYPOINT Insider, TorBox API key) loads; replace it with our own capture when possible.
- [ ] Does Fusion show catalogs without a metadata addon? The official AIOStreams template brings streams only and its docs add AIOMetadata for catalogs.

Still to check on the actual device:

- [ ] Stremio on Apple TV: reproduce the missing audio track names, note the Stremio
      version, and check whether Infuse and VLC show the names for the same file.
- [ ] Is Fusion still downloadable in our region's App Store? Re-check the list in 2.8.
- [ ] Does AIOStreams work in Vidi (it supports only part of the addon API)?
- [ ] Does **VLC** appear in Fusion's player list on tvOS (the store listing says
      yes; the community guide only shows Infuse)?
- [ ] Do Outplayer / VidHub appear there too?
- [ ] Exact location of **Sync After External Playback**.
- [ ] Does VLC handle our typical 4K files without stutter?
- [ ] Which AIOStreams source addons give the best results with TorBox on the public
      instance.
- [ ] Is the public instance enough, or do we hit rate limits in daily use?

---

## Appendix D – Sources

**Sources used**

- TorBox pricing: <https://torbox.app/pricing>
- TorBox with Stremio-style addons: <https://docs.elfhosted.com/guides/media/torbox-stremio-addon/>
- AIOStreams setup guide: <https://docs.elfhosted.com/stremio-addons/guide/aiostreams-setup/>
- AIOStreams official docs: <https://aiostreams.org/configuration/setup/>
- TorBox API authentication: <https://api-docs.torbox.app/docs/authentication>
- TorBox account settings instructions: <https://support.torbox.app/en/articles/9907934-how-to-add-torbox-to-jdownloader2>
- Firecore audio limitations: <https://support.firecore.com/hc/en-us/articles/217735707-Audio-Options-Capabilities>
- Fusion on the App Store: <https://apps.apple.com/us/app/fusion-media-center/id6759285919>
- Fusion community guide: <https://guide.betterer.cc/>
- Fusion install walkthrough: <https://troypoint.com/fusion-media-center/>
- Infuse features and pricing: <https://firecore.com/infuse>
- VLC for Apple TV: <https://www.videolan.org/vlc/download-appletv.html>
- Stremio on Apple TV, availability: <https://docs.elfhosted.com/guides/media/stremio-on-apple-tv/>
- Stremio Lite on the App Store (version history): <https://apps.apple.com/fj/app/stremio-lite/id6741710156>
- Stremio bug tracker: <https://github.com/Stremio/stremio-bugs/issues>
- Reported App Store removals: <https://forums.macrumors.com/threads/apple-removes-multiple-media-apps-from-the-app-store.2486586/>
- Vidi on the App Store: <https://apps.apple.com/app/vidi-media-center/id6648776878>
- External players overview: <https://docs.elfhosted.com/stremio-addons/guide/external-players/>

---

*Use this setup only for content you have the right to access. Laws on streaming and
downloading differ by country.*
