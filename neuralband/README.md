# NeuralBand

A camera-free wrist controller for the Mac. A Seeed XIAO nRF52840 Sense sits in a 3D-printed cradle on my wrist and streams its gyroscope and accelerometer over USB to a native Swift app. The first build steers the Mac pointer as you turn your wrist. The second adds joystick-style steering so the pointer keeps moving while you hold a tilt. The app also has a puck trainer, a five-gate FPV simulator, and a Workspace mode that steers the pointer across Mac apps. Muscle input for click and drag is next.

![The NeuralBand cursor test window after a successful simulated drag: input and motion settings on the left, the puck dropped in its ring on the right, and the stream status at 100 Hz](media/web/cursor-test.webp)

On December 3 I calibrated the band at neutral and flew the five-gate simulator on my Mac with wrist steering. The scoreboard showed 10.5 seconds, all five gates, and zero misses. Six days earlier, before the board arrived, I was steering a test cursor with the arrow keys.

## Why I'm building this

I started with a camera-free wrist controller for the Mac. Now I want to use the same band to fly a drone in first person. The desktop pointer gives me a way to tune steering and test how predictably it stops. The first five-gate simulator course now runs on the Mac. I'm putting everyday workspace control first and keeping the simulator for practice.

## Status

**Building. Mac pinch preview ready for MyoWare integration.**

| Area | State |
|---|---|
| Hardware | A Seeed XIAO nRF52840 Sense in a printed curved cradle (v0.3), streaming gyro and accelerometer data over USB at about 100 Hz |
| Gyro rate mode | Tested live: three wrist-steered puck drops, and the band moved the real Mac pointer. Crossing a wide display took more wrist rotation than was comfortable. |
| Joystick mode | Holding a tilt keeps the pointer moving. Returning to neutral stops it. Both the original and guided joystick profiles were tried live on the Mac. |
| Mac app | Native Swift app with saved speed tuning, a guided calibration toggle, and keyboard shortcuts for repeat tests. All 24 Swift tests passed. |
| FPV simulator | Five gates with assisted first-person flight. The latest Original and Guided runs each took 10.9 seconds with zero misses. |
| Workspace | Wrist steering stays active across Mac apps in the Workspace preview. Keyboard shortcuts handle click, drag, and scroll. |
| Muscle input | Mac pinch calibration and click/drag passed synthetic tests. Live testing needs the MyoWare sensor and battery-powered wireless link. |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code, firmware, CAD and planning notes are in a private repository. This folder holds the write-up and real output.

## What it looks like

There are no photos of the band on a wrist here yet. These are the real app and the real CAD of the printed cradle.

**The cursor trainer came first.** Before the board arrived, I steered a pointer with the arrow keys, held Space to grab a puck, and dropped it in a ring. The keyboard and the USB board feed the same calibration and pointer code, so the steering could be tuned before any hardware existed.

![The cursor test after a completed drop: Simulation input, sensitivity 12, dead zone 1.5°/s, axis choices, and the puck sitting in its ring](media/web/cursor-test.webp)

**The cradle went through three revisions.** v0.1 is a flat bench cradle with an open USB-C channel. v0.2 adds swept grips and outboard strap slots. v0.3 keeps that top and curves the underside by 2 mm so it sits on the wrist. The printed v0.3 holds the board for every live test so far.

![Rendered from the three released 3MF meshes at the same scale: v0.1 bench cradle, v0.2 sculpted cradle, v0.3 wrist-fit cradle, the v0.3 underside, and a section showing the 2 mm center relief](media/web/cradle-evolution.webp)

**The first print file.** A preview generated from the actual v0.1 3MF mesh, with the open USB end and two strap slots.

![CAD preview of the orange v0.1 bench cradle with two strap slots](media/web/concept-07-bench-cradle-cad.webp)

## How it works

```mermaid
flowchart LR
    subgraph wrist["On the wrist"]
        IMU["LSM6DS3 IMU<br/>gyro + accelerometer"]
        FW["NeuralBandIMU.ino<br/>NB2 frames, about 100 Hz"]
        EMG["MyoWare 2<br/>forearm muscle, next"]
    end
    subgraph mac["Mac app, Swift"]
        SI["SerialInput<br/>USB serial"]
        CS["CursorSession<br/>calibration + profiles"]
        GY["PointerEngine<br/>Gyro rate"]
        JS["JoystickEngine<br/>+ GuidedSteering"]
        PI["PinchInput<br/>click and hold"]
    end
    subgraph out["Where it steers"]
        PT["Puck trainer"]
        FPV["FPV gate course"]
        WS["WorkspaceControl<br/>the real Mac pointer"]
    end
    IMU --> FW -- "USB" --> SI --> CS
    EMG -. "NB3 envelope, planned wireless" .-> SI
    CS --> GY
    CS --> JS
    CS --> PI
    GY --> PT
    JS --> PT
    JS --> FPV
    JS --> WS
    PI --> WS
```

**The rule that shapes everything: stopping always lets go.** The band moves the real pointer and presses real mouse buttons, so it must never keep doing either after I stop controlling it. The first real-pointer test was armed by hand and ended after 20 seconds, on Esc, when the app lost focus, or when the stream dropped. Workspace Control starts off every launch, has a stop shortcut that works from any app, and releases a held button when it stops, loses the bracelet stream, switches workbench or the Mac sleeps. A drag stops on its own after a 20-second hold. The pinch preview disarms itself when the muscle signal is interrupted or saturated. Before any new gesture is added, a held button has to release on disconnect, and ordinary typing and reaching must not click.

I built it in eight steps, each sitting on the one before it.

### Step 1: a cursor trainer before the board arrived

```mermaid
flowchart LR
    KB["Arrow keys + Space<br/>keyboard simulator"] --> PE["PointerEngine.swift<br/>calibration, dead zone, smoothing"]
    FW["NeuralBandIMU.ino<br/>NB1: 3 gyro axes,<br/>sequence + timestamp"] -. "USB CDC, not yet live" .-> PE
    PE --> CT["CursorTask.swift<br/>grab the puck, drop it in the ring"]
```

- **Relative 2D steering.** Small wrist rotations are enough to steer a pointer, so the first version steers a 2D cursor in a test window instead of tracking the hand in 3D.
- **One code path.** The keyboard simulator exercises calibration and drag behavior using the same pointer logic as USB input.
- **Firmware with checks built in.** Each frame carries a sequence number and a device timestamp so the app can check timing and continuity. It compiled, and a simulated bench test exercised frame formatting, timer and sequence rollover, and reconnect.
- **Space to grab.** Muscle input waits until pointing is comfortable, so a keyboard key stands in for grab and release.

### Step 2: a cradle to hold the board

```mermaid
flowchart LR
    V1["cradle.py<br/>v0.1 bench"] --> V2["bench_cradle.py<br/>v0.2 sculpted"] --> V3["wrist_cradle.py<br/>v0.3 wrist fit"]
    V3 --> MF["3MF mesh"] --> PS["PrusaSlicer"] --> PR["Printed cradle<br/>XIAO taped in"]
    SC["Seeed board CAD"] -. "clearance check" .-> V1
```

- **CadQuery scripts.** Each revision is a Python script that writes a 3MF, so the shape can be changed and re-exported.
- **Checked against the real board.** v0.1 was checked for clearance against Seeed's CAD and sliced without supports.
- **v0.2 and v0.3.** v0.2 turned the orange concept render into swept grip wings. v0.3 added a shallow 2 mm curve underneath, which needs supports from the build plate.
- **Concept renders to aim the build.** I also made AI-generated design studies of later stages. They are concepts, not hardware, and live in the [handoff](HANDOFF.md#2-next).

### Step 3: live wrist steering

```mermaid
flowchart LR
    X["XIAO Sense<br/>in the v0.3 cradle"] -- "USB, about 100 Hz" --> SI["SerialInput.swift"]
    SI --> PE["PointerEngine.swift<br/>Gyro rate"]
    PE --> CT["Puck trainer"]
    PE --> CG["Core Graphics<br/>mouse-moved events"]
    CG --> MP["Real Mac pointer<br/>20-second trial"]
```

- **Gyro rate.** The pointer moves while the wrist turns. Small, slow turns give fine control.
- **First fit.** Tightening the mount and adjusting axes and inversion made all four directions usable.
- **Saved profile.** Settings reload after reopening the app, so comparisons are repeatable.
- **The reach problem.** On a wide display I ran out of comfortable rotation before reaching the far side. That set up the next step.

### Step 4: joystick steering

```mermaid
flowchart LR
    NB2["NB2 frames<br/>gyro + accelerometer"] --> JE["JoystickEngine.swift<br/>tilt from calibrated neutral"]
    JE --> DZ["Neutral dead zone<br/>stop at rest"]
    JE --> RC["Response curve<br/>farther tilt, faster"]
    RC --> TU["Per-direction speeds<br/>+ wearing-wrist boost"]
    TU --> MP["Mac pointer"]
```

- **Hold to keep moving.** The app estimates tilt relative to a calibrated neutral. Hold a tilt to keep moving at a steady speed; return to neutral to stop.
- **Gravity as the reference.** A complementary filter follows the gyro and uses the accelerometer to correct the gravity estimate, which keeps tilt from drifting.
- **Both modes kept.** Gyro rate and Joystick save their settings separately, so the screen-reach comparison stays repeatable.
- **Tuned on the wrist.** Left, right, up and down got their own speeds, plus a boost for the wearing wrist and corrections for the wrist's natural outward dip and inward rise.

### Step 5: guided calibration

```mermaid
flowchart LR
    H["12 held tilts<br/>3 per direction"] --> R["Drift ratio per hold<br/>across vs. along"]
    R --> M["Median + MAD<br/>per direction"]
    M --> GP[("GuidedSteeringProfile<br/>saved per wrist + axes")]
    GP --> AP["Trim matching drift,<br/>keep primary speed,<br/>fade near diagonals"]
    AP --> T{"Guided toggle"}
```

- **Learn the drift.** Twelve wrist holds teach the app how much a straight tilt tends to drift across the intended direction.
- **Small and bounded.** The median estimates the usual drift, and the median absolute deviation estimates how much it varies. Both are bounded and saved as four sets of coefficients.
- **Easy to compare.** The guided toggle switches between the learned correction and my original settings without touching anything else.
- **Honest result.** Guided felt better to me, but the pointer traces were mixed. Details are in the [build log](BUILDLOG.md#step-5--guided-calibration).

### Step 6: the FPV gate course

```mermaid
flowchart LR
    B["Bracelet<br/>pitch + roll"] --> FF["FPVFlight.swift<br/>assisted flight"]
    K["Keyboard<br/>W S climb · A D yaw"] --> FF
    FF --> G["Five gates in order<br/>retry a miss from behind"]
    G --> FP["FPVPractice.swift<br/>latest time + misses<br/>per profile"]
```

- **Same profiles.** The simulator reuses the Original and Guided joystick profiles with the same dead zone, direction speeds and wrist boost.
- **Split controls.** The wrist handles pitch and roll. The keyboard handles altitude and yaw.
- **Pauses safely.** Esc, losing focus, or a stale USB stream pauses the run.
- **Practice, not a verdict.** The course left little room for error, and both profiles came out equally easy.

### Step 7: Workspace control

```mermaid
flowchart LR
    JE["Joystick steering"] --> WC["WorkspaceControl.swift"]
    HK["WorkspaceHotKeys.swift<br/>click · right-click ·<br/>scroll mode · stop"] --> WC
    WC --> EV["Core Graphics events<br/>click, drag, scroll"]
    EV --> APPS["Any Mac app"]
    WC -. "stop, stream lost, sleep" .-> REL["Release held button"]
```

- **Across apps.** Wrist steering stays active while I switch apps.
- **Keyboard for buttons, for now.** Global shortcuts handle click, double-click, right-click, drag and scroll until muscle input can do it.
- **Verified so far.** Clicks and right-clicks reached a separate Mac window, the scroll toggle worked, and the stop shortcut released a held button.

### Step 8: pinch to click, in preview

```mermaid
flowchart LR
    MW["MyoWare 2 envelope<br/>planned"] -. "NB3, battery + wireless" .-> PI["PinchInput.swift"]
    FIX["Synthetic NB3 test data"] --> PI
    PI --> CAL["Record rest + record pinch<br/>separate press and release thresholds"]
    CAL --> WC["WorkspaceControl<br/>press, drag, release"]
    PI -. "signal lost or saturated" .-> OFF["Disarm + release"]
```

- **Pinch, hold, relax.** Pinch to press, keep pinching while steering to drag, and relax to release.
- **Two thresholds.** A press needs about 40 ms above its threshold and a release about 60 ms below its own, so small wobbles don't toggle the button mid-drag.
- **Opt-in with a fallback.** Pinch is off until I turn it on, and the keyboard shortcuts keep working.
- **Not on skin yet.** It has only seen synthetic signals. The next step is one MyoWare channel over a battery-powered wireless link.

## How well it works

These are the numbers recorded during the build. Most are from single sessions on my own wrist, so treat them as first results, not a study.

| Measure | Result |
|---|---|
| Bracelet stream over USB | About 100 Hz |
| Wrist-steered puck drops, first live session | 3 in a row |
| Joystick top speed after the first live trials | Lowered from 1,735 to 1,382 pt/s |
| Guided calibration holds completed | 12 of 12 |
| Best guided leftward pass | About 1,317 screen points with 26 points of net upward drift. Other passes were mixed |
| First Guided FPV runs, five gates | 15.1, 13.8 and 10.3 seconds, zero misses |
| Latest FPV runs | Original 10.9 s, Guided 10.9 s, zero misses each. Guided best 10.3 s |
| Filmed Guided FPV run | 10.5 seconds, 5 of 5 gates, zero misses |
| Automated Swift tests | 24 passed (from 4 at the first bench build, then 5, 10, 17, 20) |
| Pinch detector | Passed synthetic press, release, steady-hold, noise and interrupted-input tests. No skin results yet |

## Limits

- **Muscle input is untested on skin.** The pinch preview has only seen synthetic signals. Clicks, drags and scrolling on the real band still go through keyboard shortcuts.
- **Still wired.** The board is taped into a printed cradle and runs over a USB cable. The wireless, battery-powered version is the next build.
- **The guided result is mixed.** The first comparison was freehand and used different wrist motions per pass. Guided felt better to me, but the traces didn't prove it.
- **One FPV course.** Five gates, assisted flight, on the Mac display. The result is specific to these five gates and didn't separate the two profiles. No goggles and no real drone yet.
- **Open checks.** A real wrist-driven drag and scroll through everyday apps, a physical disconnect during a puck grab or a keyboard drag, and a measured resting-drift check are still open.
- **Tilt only.** Joystick steering responds to tilt relative to gravity. Turning a flat board like a compass doesn't produce sustained motion. It steers a 2D pointer; it doesn't track the hand in 3D, because position from a small IMU drifts.
- **Fit matters.** Calibration depends on the wearer and how the band sits. After refitting, recalibrate.
- **Mac only for now.** macOS 13 or later, with Accessibility permission to move the pointer.
- **Privacy.** Personal muscle-signal and motion recordings, calibration coefficients and pointer traces stay on my Mac. Synthetic traces are enough to reproduce software problems.
- **Renders are renders.** The concept images in the build log and handoff are AI-generated design studies, not photos of hardware.

## Built with

Seeed XIAO nRF52840 Sense (LSM6DS3TR-C IMU) · Arduino CLI with Seeed's mbed core 2.9.3 and the Seeed LSM6DS3 library 2.0.7 · Swift, SwiftUI and Core Graphics on macOS · XCTest · CadQuery and PrusaSlicer for the cradle · MyoWare 2 muscle sensor (next).

## Layout

```
neuralband/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     build steps, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      app screenshot, cradle CAD renders, and AI-generated concept renders
```
