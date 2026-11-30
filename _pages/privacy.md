---
permalink: /privacy/
title: "Privacy Policy"
modified: 2026-11-30
---

{% include base_path %}

{% include policy-tabs/style.html %}

<p class="privacy-intro">This page collects the privacy policies for the websites and apps I operate. Select a site or app below. Each site also serves its own policy at its <code>/privacy</code> address; where a site's own policy and this page differ, the site's own policy applies. Terms of use are on the <a href="{{ base_path }}/terms/">terms page</a>.</p>

<div class="privacy-wrap" markdown="1">

{% include policy-tabs/tablist.html %}

<!-- ───────────────────────────── CHR Tasks ───────────────────────────── -->
<div class="privacy-panel" id="chr" role="tabpanel" aria-labelledby="tab-chr" tabindex="0" markdown="1">

## CHR Tasks (chr.nml.wtf)

<p class="privacy-meta"><span>Applies to: the browser-based research tasks at chr.nml.wtf</span><span>Effective: 2024-09-05</span><span>Updated: 2026-02-05</span><span>Site copy: <a href="https://chr.nml.wtf/privacy">chr.nml.wtf/privacy</a></span></p>

The CHR (Click-Hold-Release) site hosts browser-based behavioral tasks used in research on human input devices. This policy describes what is collected when you run a task and submit its results, and how that data is used.

### Data collected

When you select **Submit** at the end of a task, the following is stored:

- **Session information**
  - The identifier you enter in the form
  - Average click time and average release time
  - Trial completion and accuracy
  - The task you ran, and the date and time of the session
  - The input method used during the session
  - Detailed, timestamped binary logs of task state and input state
- **IP address and approximate location.** Your IP address is sent to [ipinfo.io](https://ipinfo.io) to look up city, region, country and Internet service provider. The IP address and the returned location are stored with the session.
- **Device information.** Device type, browser version and operating system, used to keep the tasks working across devices.

### Access logs and sign-in

- **Request metadata.** The server records IP address, timestamp and requested path for each request, for security monitoring, debugging and audit logging.
- **Cloudflare Access.** Protected parts of the site require sign-in through Cloudflare Access with a one-time code sent to your email. The verified email address is forwarded to the task server and recorded in the access logs for security, auditing and administration.

### Use of the data

- **Performance tracking:** reaction times, accuracy and overall score for each session.
- **Research and development:** de-identified data informs the design, difficulty and usability of future tasks.
- **Technical support:** browser- or device-specific problems are diagnosed from the device information.

### Retention, security and sharing

Data is retained as long as needed for these purposes and for legal, accounting or reporting obligations. De-identified data may be kept indefinitely for research. Physical, electronic and administrative safeguards protect the stored data. Personal data is not shared with third parties for marketing. De-identified, aggregated data may be shared for research and academic purposes.

### Your rights

You may request access to your data, request deletion of personal data (for example, your identifier or IP address), or withdraw consent to further collection. Withdrawing consent may affect participation in future tasks.

### Contact

info at nml dot wtf

</div>

<!-- ───────────────────────────── Muse Arcade ───────────────────────────── -->
<div class="privacy-panel" id="arcade" role="tabpanel" aria-labelledby="tab-arcade" tabindex="0" markdown="1">

## Muse Arcade (arcade.murphylab.net)

<p class="privacy-meta"><span>Applies to: the Muse Arcade lobby and its eleven games</span><span>Updated: 30 November 2026</span><span>Site copy (game by game): <a href="https://arcade.murphylab.net/privacy">arcade.murphylab.net/privacy</a></span></p>

Muse Arcade is operated primarily for academic research. It hosts a shared lobby and eleven games, each of which is a separate research task with its own database. The arcade's own policy page is generated from the running server's configuration and lists what each game records; it is the authoritative version.

### Purposes

1. **Academic research.** Studying how people learn and control games, including with experimental input devices such as myoelectric (EMG) interfaces, by relating inputs, game state and outcomes over time.
2. **Usage and interest.** Measuring how much the arcade is used and which games hold players' interest.
3. **Running the arcade.** Sign-in, saved progress, leaderboards and replays, the shared lobby, tickets and the shop.

The data is not sold, not used for advertising, and not shared with advertisers or data brokers. The arcade loads no third-party tracking scripts.

### Recorded for every signed-in account

| Category | What is recorded | Visible to |
|---|---|---|
| Sign-in identity | Your email address, as verified by the site's Cloudflare Access login. | The arcade's operators |
| Arcade account | Lobby username, equipped avatar skin, owned items, ticket balance and history, Claw Machine plays and prizes, finished tutorials, lobby detail setting, last Player chosen. | Username, skin and worn trophy are shown to other players in the lobby |
| Players and controls | Player names you create, which games each Player appears in, and each Player's control settings. | You and the operators; Player names appear on leaderboards |
| Game results | Each game's runs, scores and replays for your Players. | Leaderboard rows and replays are visible to every signed-in player |
| Live lobby presence | While the lobby is open: avatar position, facing, speed and current cabinet. The relay keeps these events for 60 seconds. | Other players in the lobby at the same time |
| Page visits and focus time | For each lobby, game, profile or install page you open: your email, the page path (never its query string), open and close times, and when the tab was visible and focused, reported every 15 seconds. | You (visit history on your profile page) and the administrators |

### Per-game data

Each game saves its own results on the arcade server: Player name, run outcomes and scores, and for most games a frame recording used for replays. The games are Flappy Bot, Voxel Rush, Kernel Panic, Survival Agent, Cloud Dash, Token Hero, MUSE MAN: Server Breakout, Autonomy Run: Temple of Prompts, Agentfall, Schema Blaster and THIS IS ART. THIS IS ART also stores your drawing projects; skins and prizes you publish from it are visible to other players. The [arcade's privacy page](https://arcade.murphylab.net/privacy) lists the fields each game saves.

### Research recordings (CTRL-R)

Detailed recordings occur only when a CTRL-R research pipeline runs on the machine you play on and the browser is opted in (or the arcade is served from that machine). The browser connects to the pipeline directly; the arcade server does not receive the recording.

- Each run is recorded to an HDF5 file by the pipeline, labelled with the participant ID and session block the pipeline assigns.
- Recordings contain game state, key presses and releases, pointer movement (up to 20 times a second) and a periodic score report, alongside any sensor signals the pipeline records, such as EMG or motion sensors.
- Keystrokes typed into text fields are never recorded.
- In the lobby, the pipeline also receives movements between cabinets, with your email and last chosen Player.
- Annotations produced while no pipeline is connected are discarded.

### Cookies, browser storage and service providers

Game settings, saved progress, the research-link opt-in and the lobby's resume token are kept in your browser's storage. Cloudflare Access verifies your identity at sign-in. The site is delivered through Cloudflare, which processes each request (including your IP address) and may collect aggregate page-load statistics.

### Your choices

- **Play without research recording:** open `/?ctrlr=off` to switch the research link off in your browser, or choose *Play without recording* when a game asks.
- **Review your records:** your profile page lists your Players and your visit history.
- **Delete a Player:** deleting a Player on your profile page removes its runs and replays from every game.
- **Deletion or a copy of your data:** contact the arcade's operators. Records already included in a research dataset are handled under that study's data procedures.

</div>

<!-- ───────────────────────────── TabletHID ───────────────────────────── -->
<div class="privacy-panel" id="tablet" role="tabpanel" aria-labelledby="tab-tablet" tabindex="0" markdown="1">

## TabletHID (tablet.nml.wtf)

<p class="privacy-meta"><span>Applies to: TabletHID for Android and TabletHID for iOS</span><span>Updated: May 2026</span><span>Site copy: <a href="https://tablet.nml.wtf/privacy">tablet.nml.wtf/privacy</a></span></p>

TabletHID turns an Android or iOS tablet into a Bluetooth HID peripheral (mouse, gamepad and keyboard macros). Core input control is local Bluetooth between your device and your host computer. There are no accounts, no analytics and no advertising. The optional Community Configs feature makes network requests only when you browse, apply or upload shared layouts.

### Data collected

For core Bluetooth control, nothing is collected:

- No names, email addresses or account information
- No usage analytics or crash telemetry
- No location data
- No advertising identifiers
- No device or config data sent to a TabletHID server unless you use Community Configs

### Bluetooth

The app uses your device's Bluetooth hardware to act as a BLE HID-over-GATT peripheral. Input reports are sent directly to the paired host computer and are never sent to any server. The iOS transport is experimental.

- **Android permissions:** `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT` and `BLUETOOTH_SCAN`, to advertise as a Bluetooth LE peripheral and connect to the host. A foreground service with a persistent notification keeps the connection alive while the screen is off; it performs no network activity.
- **iOS:** Bluetooth access, for the same purpose.
- **Network:** Android requests `INTERNET` only for Community Configs. iOS uses standard HTTPS for the same feature.

### Local storage

Configuration preferences (sensitivity, button layout, keyboard macros, profiles, Bluetooth/HoG server name, onboarding flag, last connected host address) are saved on the device (SharedPreferences on Android, UserDefaults on iOS), together with a cache of Community Config records you browse. They leave the device only if you upload a Community Config.

### Community Configs

Community Configs are optional and user-initiated.

- **Browsing** requests public layout records from the TabletHID server.
- **Applying** a config requests that record by ID and increments its public download count. No accounts are used, and who applied a config is not stored.
- **Uploading** sends the profile name, layout/config JSON, optional description, tags, category, app version, device model or hardware identifier, OS version or API level, and screen dimensions and density. Uploaded configs are public, including the device/OS summary and screen metadata. Do not put personal information in the profile name, description, tags or category.

Uploaded text is user-generated and not pre-screened. Inappropriate content may be removed or edited when detected. The Community Configs server runs behind Cloudflare, which may process request IP addresses for routing, abuse prevention and rate limiting. These requests are not used for advertising or tracking.

### Third parties and children

TabletHID integrates no third-party SDKs, analytics services or advertising networks. It does not knowingly collect information from children under 13.

### Contact

[github.com/Neuro-Mechatronics-Interfaces/TabletHID](https://github.com/Neuro-Mechatronics-Interfaces/TabletHID)

</div>

<!-- ───────────────────────────── MyoHID ───────────────────────────── -->
<div class="privacy-panel" id="myo" role="tabpanel" aria-labelledby="tab-myo" tabindex="0" markdown="1">

## MyoHID (myo.nml.wtf)

<p class="privacy-meta"><span>Applies to: MyoHID for Android and MyoHID for iOS</span><span>Updated: June 2026</span><span>Site copy: <a href="https://myo.nml.wtf/privacy">myo.nml.wtf/privacy</a></span></p>

MyoHID connects to a Mudra band over Bluetooth LE and turns calibrated myoelectric gestures into mouse, keyboard and gamepad input (BLE HID-over-GATT). Signal processing and gesture-model training run on your device. There are no accounts, no analytics and no advertising. Network requests occur only when you configure and use an optional mudra-gateway server.

### Data collected

For core gesture control, nothing is collected:

- No names, email addresses or account information
- No usage analytics or crash telemetry
- No location data
- No advertising identifiers
- No signal or gesture data sent to any server operated by us

### Bluetooth

The app discovers and connects to Mudra bands and subscribes to their EMG, IMU, battery and control notifications. This data is processed on the device to decode gestures and drive controller modes. On Android the app requests `BLUETOOTH_CONNECT` and `BLUETOOTH_SCAN`; on iOS it requests Bluetooth access for the same purpose.

### Local storage

Preferences, calibration data and trained gesture models (gesture, tap and thumb models with their metadata) are saved on the device. Signal recordings you capture are stored locally unless you configure a gateway and choose to upload them.

### mudra-gateway uploads

mudra-gateway is an optional, self-hosted companion service, typically a computer on your own network or one operated by your lab. When you configure a gateway address, the app can upload signal recordings and task-event logs to it and browse session history, metrics and models from it. Requests go only to the address you configure; there is no central collection server. The operator of that gateway is responsible for the data stored there.

### Third parties and children

MyoHID integrates no third-party SDKs, analytics services or advertising networks. It does not knowingly collect information from children under 13.

### Contact

[github.com/Neuro-Mechatronics-Interfaces/NML-Mudra](https://github.com/Neuro-Mechatronics-Interfaces/NML-Mudra)

</div>

<!-- ───────────────────────────── This site ───────────────────────────── -->
<div class="privacy-panel" id="about" role="tabpanel" aria-labelledby="tab-about" tabindex="0" markdown="1">

## This site (about.murphylab.net)

<p class="privacy-meta"><span>Applies to: about.murphylab.net</span><span>Updated: 30 November 2026</span></p>

This is a static personal website. It has no accounts, forms, comments, advertising or analytics, and sets no cookies.

### Hosting

The site is hosted on GitHub Pages. GitHub receives standard request data, including your IP address, to serve and secure the site. See the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Third-party resources

Pages load an animation library from `cdn.jsdelivr.net`, MathJax from `cdnjs.cloudflare.com` and the site icon from `raw.githubusercontent.com`. Those providers receive the request, including your IP address and browser user agent, when your browser fetches the files. Links to other sites lead to services with their own privacy policies.

### Browser storage

The light/dark theme toggle stores your choice under the key `site-theme` in your browser's local storage. It stays on your device.

<details markdown="1">
<summary>CardGame2D (legacy Google Play test app)</summary>

This section applies to the CardGame2D test app on the Google Play Store. Effective 2023-01-23.

- **Information collection.** The app may ask you to sign in with a Google Play account. That information is retained on your device and is not collected by me.
- **Third-party services.** The app uses [Google Play Services](https://www.google.com/policies/privacy/), which may collect information used to identify you.
- **Log data.** If the app encounters an error, Google Play Services may collect log data such as device IP address, device name, operating system version, app configuration, time and date of use, and other statistics.
- **Cookies.** The app does not use cookies explicitly. Third-party libraries it uses may.
- **Children.** The app is not directed at children under 13. Personal information found to have been provided by a child under 13 is deleted.
- **Contact.** max.murphy11@gmail.com

</details>

### Contact

max.murphy11@gmail.com

</div>

</div><!-- .privacy-wrap -->

<p class="privacy-intro">Policies on this page may be updated. Each tab shows the date its policy was last changed.</p>

{% include policy-tabs/script.html %}
