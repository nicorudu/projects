# RuedaTV

Our living room TV's own home screen: the week's shared family calendar, the weather, a square that shows sketches sent from a phone, a reminders list, and a dock of streaming apps in their brand colors. It goes light at sunrise and dark at sunset, and plays a RuedaTV intro every time the TV turns on. It runs on a Google TV stick plugged into our Roku TV, on top of the open-source [Free My TV](https://github.com/simbasjungles/free-my-tv) launcher.

<a href="https://youtu.be/8oNfE3YpHss"><img src="https://i.ytimg.com/vi/8oNfE3YpHss/maxresdefault.jpg" width="720" alt="Watch the video: Claude HACKED &amp; Fixed My UGLY Roku TV!"></a>

The hardest part was getting the intro to play at the right moment. The stick and the TV wake up separately, so the stick can be awake while the TV is still dark. Our TV announces that it's on over HDMI-CEC, in one line of the stick's system log, but Android apps can't read CEC. So the home screen starts a small loop through the TV's own ADB that watches the log for that line and tells the page. Then it waits about two seconds for the TV's "switching input" card to clear, and the intro plays as the picture comes up.

## Watch the walkthrough

[Watch the video](https://youtu.be/8oNfE3YpHss) · [Make one for your TV](https://nicorueda.com/ruedatv)

The setup page has the Claude Code prompts from the video, starting with the one that cleaned the ads off our TV.

## Why I built this

Our TV came full of ads and apps we couldn't remove. I wanted a home screen that shows what our family actually uses: the week's plans, the weather, little drawings we send each other, and our apps, with nothing sponsored.

## Status

In use every day on our TV.

| Area | State |
|---|---|
| Hardware | A Google TV stick plugged into our Roku TV |
| Home screen | Calendar for the week, weather, sketch square, reminders card and app dock, drawn as a web page inside the launcher |
| Intro | Plays when the TV reports power-on over HDMI-CEC; any button skips it |
| Sketches | Drawn on a phone and relayed through a small Cloudflare Worker on our own account; shows on the TV within about 20 seconds |
| Reminders | A shared Reminders list sent by an iPhone Shortcut to the same Worker; the TV shows up to 7, soonest first |
| Privacy | No private links, names or tokens in the code. They go straight to the TV, and a privacy check runs before every commit. |
| Setup guide | Written so anyone can install it with Claude Code and add each extra one at a time |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up.

## What it looks like

There are no screenshots here yet. The real screen shows our family's calendar, sketches and reminders, and those stay private. The [video](https://youtu.be/8oNfE3YpHss) shows it running on our TV.

**The layout.** The page is designed at 1920×1080 and scaled to the TV's screen:

- **Top:** the time and date, a weather chip, and a settings button that opens Free My TV's settings.
- **The sketch square:** the latest drawing from a phone, with who sent it and when. Empty, it says "Draw on your phone and tap Send".
- **Reminders:** a card in the top middle with the shared list, soonest first.
- **This week:** seven days across the middle, starting with Today and Tomorrow. A busy day shows "+N more" instead of overflowing.
- **The dock:** the shelf's streaming apps, each glowing in its brand color when it has focus.
- **The intro:** four colored orbs come together like a TV's startup logo, then the name, then it dissolves into the home screen.

Everything sits on frosted glass, light from sunrise to sunset and dark after.

## How it works

```mermaid
flowchart LR
    subgraph phone["Phones"]
        DRAW["Drawing page"]
        SC["iPhone Shortcut<br/>Reminders list"]
    end
    subgraph cf["Our Cloudflare account"]
        W["Sketch relay<br/>worker.js"]
        KV[("Workers KV<br/>DRAWINGS")]
    end
    subgraph tv["Google TV stick"]
        FMT["Free My TV<br/>launcher + Original undo"]
        WH["WebHome.java<br/>WebView + window.TV"]
        PAGE["home/index.html<br/>app.js · ics.js"]
        SEC[("Private files<br/>calendar link, relay, token")]
    end
    CAL["Shared calendar<br/>private iCal link"]
    OM["Open-Meteo<br/>weather, sunrise, sunset"]
    DRAW --> W
    SC --> W
    W <--> KV
    FMT --> WH --> PAGE
    SEC --> WH
    WH -- "fetches for the page" --> W
    WH -- "fetches for the page" --> CAL
    PAGE --> OM
```

**The rule that shapes everything: nothing private goes in the code.** The home screen needs three private things: the calendar's private link, the sketch relay's address and its token. Anyone with the calendar link can read the calendar, and anyone with the token can draw on our TV. So none of them is in a file. They're sent straight to the TV over ADB into the app's private files, and the page asks the TV for them when it starts. The page's own settings file stays empty. A privacy check runs before every commit and on every push, and stops one that holds a calendar link, a relay address or a token.

### Step 1: Free My TV underneath

```mermaid
flowchart LR
    CLEAN["Clean-up prompt<br/>ADB, undo list first"] --> TVOK["Ads and bloat off<br/>disabled, never uninstalled"]
    FMT["Free My TV<br/>HomeMode, Watchdog"] --> HOME["HomeActivity<br/>Home button"]
    HOME --> ORIG["Home Screen > Original<br/>one setting to undo"]
    HOME --> WH["WebHome.java<br/>when the build has home/"]
```

- **It started with a clean-up.** The first prompt from the video connects Claude Code to the TV over ADB, saves an undo list before it touches anything, and turns off the preinstalled ads and bloat once I say OK. Apps are disabled, never uninstalled.
- **Built on Free My TV.** RuedaTV is my take on [Free My TV](https://github.com/simbasjungles/free-my-tv) by simbasjungles (MIT license), which does the hard part: swapping the TV's home screen safely, with one setting to undo it. RuedaTV adds the web home screen, the intro and the sketch and reminders relay.
- **One hook into it.** When a build carries `app/assets/home/`, Free My TV's home activity shows RuedaTV's page instead of its own home screen. The switch, the undo and the watchdog are untouched.
- **Built from this repo.** Free My TV's released APK has no RuedaTV home screen, so it's built with `build.sh` and installed over ADB.

### Step 2: the web home screen

```mermaid
flowchart LR
    WH["WebHome.java<br/>window.TV bridge"] -- "apps, launch, settings" --> APP["app.js<br/>dock, clock, theme"]
    WH -- "get url: no CORS" --> APP
    APP --> ICS["ics.js<br/>reads the calendar"]
    APP --> OM["Open-Meteo<br/>every 15 min"]
    APP --> CSS["style.css<br/>frosted glass, 1920×1080"]
```

- **A web page inside the launcher.** `WebHome.java` shows `index.html` in a WebView and gives it a small bridge: the shelf's apps with their icons and brand colors, opening an app, opening the settings, the private links, and fetching a URL from the TV so the page has no cross-site limits.
- **The week.** `ics.js` is a small calendar reader: timed and all-day events, events over several days, daily, weekly, monthly and yearly repeats, skipped and moved dates, and cancelled events. The calendar is fetched again every 30 minutes and at the start of a new day.
- **Weather and light.** Open-Meteo gives the temperature, the conditions and today's sunrise and sunset, with no key. The page goes light at sunrise and dark at sunset. The city is picked on the TV, not stored in the code.
- **Scaled, not reflowed.** The design is fixed at 1920×1080 and scaled to the screen, and the TV's font size setting is ignored so the layout can't break. The glass is drawn without live blur or images, so it stays smooth on a 2 GB stick.

### Step 3: the intro when the TV turns on

```mermaid
flowchart LR
    CEC["TV reports power on<br/>HDMI-CEC, in the log"] --> LOOP["CEC watch<br/>loop through the TV's own ADB"]
    LOOP -- "TV_ON broadcast" --> WH["WebHome.java<br/>tvCameOn"]
    STICK["Stick wakes<br/>screen, HDMI, display"] -. "waits 6 s for the TV" .-> WH
    WH -- "after the TV's<br/>input card, ~2.2 s" --> JS["app.js onTvWake"]
    JS --> INTRO["#intro in index.html<br/>orbs, then the name"]
```

- **Waiting for the TV, not the stick.** The stick's own signs (its screen waking, HDMI coming back, the display turning on) come first, but the TV may still be dark. So a sign from the stick waits 6 seconds and plays only if the TV hasn't reported in. Without that, putting the stick to sleep with the TV played the intro while the TV was still starting and showed nothing.
- **Reading CEC without CEC access.** Apps can't read HDMI-CEC, but ADB's shell can read the system log. The home screen starts a loop through the TV's own ADB that watches for the power-on report and broadcasts it to the app. A restart ends the loop, and the home screen starts it again. Original and the watchdog's revert stop it.
- **Once per start.** The intro plays at most once in 20 seconds, so several wake signs don't stack up.
- **Smooth on a stick.** The animation uses only transform and opacity. Any button on the remote skips it.

### Step 4: sketches and reminders

```mermaid
flowchart LR
    P["Drawing page<br/>from the Worker"] -- "PNG, from=name" --> W["worker.js<br/>token on every call"]
    S["iPhone Shortcut<br/>one line per reminder"] -- "POST /api/reminders" --> W
    W <--> KV[("Workers KV")]
    TV["app.js<br/>polls meta and reminders"] -- "through window.TV" --> W
```

- **A relay on our own account.** One small Cloudflare Worker on the free plan serves the drawing page, keeps the latest drawing and the reminders list in Workers KV, and answers only links that carry the token.
- **Shortcuts on the drawing page.** It remembers who's drawing on that phone and shows it on the TV as "From …", sends a red heart in one tap, and can copy its own link for the home-screen shortcut.
- **Reminders from an iPhone Shortcut.** The Shortcut sends the open reminders as `due|title` lines. The relay reads ISO dates and also the iPhone's usual date format. The TV checks every 20 seconds and shows up to 7, dated ones first, soonest at the top.
- **Names live in Cloudflare.** Who draws is an optional setting on the Worker, never in the code.

### Step 5: a setup guide, and keeping it private

```mermaid
flowchart LR
    G["RUEDATV.md<br/>setup guide"] --> CC["Claude Code<br/>one extra at a time"]
    CC --> SK["send_key.py<br/>asks for the value, not shown"]
    SK -- "adb content write" --> SEC[("Secrets<br/>app's private files")]
    HOOK["pre-commit hook"] --> PC["privacy_check.py"]
    CI["Privacy check workflow<br/>every push"] --> PC
```

- **A guide anyone can follow.** Install with Claude Code, then add a shared calendar, sketches from a phone, reminders and your own intro, one at a time.
- **Private links go to the TV.** `send_key.py` asks for the link or token without showing it and writes it into the app's private files over ADB. The TV only answers whether it arrived, never the value.
- **Two safety nets.** The same check runs before every commit and on every push, and names the file and line, never the value.
- **Sign-ins stay with the person.** For Cloudflare they sign in themselves. No password or API key goes into a chat.

## Limits

- **Google TV and Android TV only.** Android 9 or newer for the private links. LG and Samsung builds in the repo are Free My TV's and have no RuedaTV home screen.
- **Updates aren't automatic.** Free My TV's Updates row follows Free My TV, not RuedaTV. To update, pull the repo, rebuild and reinstall. Links, city and settings stay on the TV.
- **The intro depends on the TV.** It wakes on the power-on report our TV sends over HDMI-CEC. Another TV may report it differently, and then its log has to be read to find what it sends. A TV without CEC gets the intro from the stick's own wake signs, 6 seconds later.
- **Calendar times.** Times with a time zone are read as the TV's local time, so the TV and the calendar should share a time zone.
- **Not instant.** A sketch shows within about 20 seconds, reminders are checked every 20 seconds, and the calendar every 30 minutes.
- **Reminders need an iPhone.** The list comes from an iPhone Shortcut.
- **The links are keys.** Anyone with the calendar link can see the calendar, and anyone with the sketch link and its token can draw on the TV. If one gets out, it has to be changed and sent to the TV again: deleting it from git isn't enough, because history keeps it.

What stays where:

| What | Where it lives |
|---|---|
| The code | The private repository. The home screen's settings file stays empty. |
| Calendar link, relay address, token | On the TV only, in Free My TV's private files |
| Drawings, reminders, the token, who draws | Our own Cloudflare account |
| The city | On the TV |

## Built with

Java (Android WebView) · JavaScript, HTML and CSS · HDMI-CEC through ADB · Cloudflare Workers and Workers KV · iPhone Shortcuts · Open-Meteo · Claude Code. Built on [Free My TV](https://github.com/simbasjungles/free-my-tv) by simbasjungles (MIT).

## Layout

```
ruedatv/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress, one entry per build step, newest first
└── showcase.json   short summary for the portfolio site (nicorueda.com)
```
