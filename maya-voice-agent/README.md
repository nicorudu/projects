# Maya

An AI voice receptionist for appointment-based businesses. It answers a call, books a visit, asks before it texts, and leaves the front desk a task for what happens next. It is a pilot: it runs on one server, with each business location set up on its own.

![Maya's workspace overview for one gym location: phone line offline, the Test calls tab showing five recent calls, four contacts, three bookings and four open tasks](media/web/overview.webp)

## What it is

Maya is part of ctrlshft AI. It is meant for businesses that run on appointments, such as a gym front desk. It has a built-in contact list and calendar, front-desk tasks and a confirmation outbox, and each location is set up on its own. A separate practice database holds fictional examples.

## Status

Pilot built and tested on practice calls. No phone line is connected yet, and there is no public demo.

| Area | State |
|---|---|
| Workspace | Dashboard with overview, contacts, bookings, front-desk tasks, call records and a text outbox |
| Voice | Browser microphone and a phone line, both through one server-owned bridge to the OpenAI Realtime API |
| Rules | Seven restricted tools, and a text goes out only with the caller's recorded yes |
| Practice | A scripted rehearsal call with preset caller lines, so the flow can be tried with no model and no phone |
| Phone | Twilio support is built with signed webhooks, keypad consent, transfers and a text outbox. The carrier switches are off by default |
| Tests | 66 automated tests |
| Not yet tested | Native Windows and macOS startup, a physical microphone and speaker, a production deployment, real carrier calls and real texts |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and pictures of real output.

## About the pictures

The location in the pictures is an independent demonstration of a real gym's public details, with example hours and copy I supplied. It has no affiliation with that business. Every contact, call and text in the pictures is fictional test data.

## What it looks like

**Practice a call.** I play the caller from preset lines or type my own, and Maya answers.

![The guided practice call: a caller asks to come by tonight around six, Maya confirms and asks who else is coming, with preset replies and a text box below](media/web/practice-call.webp)

**See what the call left behind.** One call produces a contact, a booking, a front-desk task and a text confirmation.

![Ben Carter's call record: number, source, duration, interests and text consent, then the booking, the check-in task and the simulated text confirmation](media/web/call-record.webp)

**Texts wait for consent.** The confirmation below is simulated, and it exists only because the caller said yes.

![The Messages view: a simulated text to Ben Carter confirming a free day pass for two, with a reminder to bring state IDs and a STOP opt-out](media/web/messages.webp)

**Hand the front desk a task.** Staff mark the guest arrived or schedule a callback.

![A front-desk task for Ben Carter: confirm attendance for 6:00 PM, with buttons to mark him arrived or schedule a callback](media/web/checkin-task.webp)

## How it works

```mermaid
flowchart LR
    C["Caller"] --> B["Voice bridge<br/>browser mic or phone"]
    B <--> M["Realtime model"]
    M -. "can only call" .-> T["7 restricted tools"]
    T --> S[("SQLite store<br/>one tenant per location")]
    S --> W["Workspace<br/>calls, bookings, tasks, texts"]
    T --> O["Text outbox<br/>only with recorded consent"]
```

**The rule that shapes everything: the model never acts on its own.** It can only call seven tools, and the tools check the rules, not the model. A text is sent only when the caller's yes is on record.

I built it in six layers, each on the one before.

### Step 1: the workspace, the store and the roles

```mermaid
flowchart LR
    UI["Dashboard"] --> API["FastAPI"] --> DB[("SQLite<br/>tenant-scoped")]
    DB --> EX["CSV and calendar exports"]
```

- **One tenant per location.** Each location has its own hours, copy and records.
- **Owner and staff roles.** Sign-in and roles come before any call.
- **The calendar is the source of truth.** Exports leave as CSV and calendar files. There is no two-way sync.

### Step 2: guided practice

```mermaid
flowchart LR
    P["practice.py<br/>scripted caller Ben and Jess"] --> D["Same tools and records<br/>as a real call"]
```

A rehearsal runs the whole flow with no model and no phone, so the rules and the pictures can be checked first.

### Step 3: seven tools and a strict consent rule

```mermaid
flowchart LR
    M["Model"] --> A["actions.py"]
    A --> T1["save contact"] & T2["get openings"] & T3["book visit"] & T4["text permission"] & T5["request callback"] & T6["transfer to team"] & T7["end call"]
```

- **Consent is a record, not a feeling.** The text tool checks stored evidence of the caller's yes.
- **One guest per visit at most.** This is a deliberate limit for now.

### Step 4: live voice in the browser

```mermaid
flowchart LR
    MIC["Browser mic<br/>24 kHz"] --> BR["Server bridge"] <--> RT["Realtime API"]
```

The server owns the connection, so keys stay off the page. When the caller talks over Maya, her speech is cut at the point the caller actually heard.

### Step 5: the phone line

```mermaid
flowchart LR
    TW["Twilio number"] --> WH["Signed webhooks"] --> BR["Same bridge<br/>8 kHz audio"]
    WH --> CO["Keypad consent<br/>press 1"]
    BR --> TR["Transfer to team"]
    OB["Text outbox worker"] --> TW
```

The phone path is built and the carrier switches are off by default.

### Step 6: the checks

An authenticated model check, a generated-caller live test in an isolated database, browser checks at two sizes, a simulated microphone test, and a Linux install with a database integrity and backup check all passed on 2026-12-16.

## Limits

- English and US phone numbers only.
- At most one guest per visit.
- One worker per SQLite database.
- No billing and no self-serve sign-up.

## Built with

Python, FastAPI, SQLite, the OpenAI Realtime API, Twilio, WebSockets, and Docker with a Caddy example for deployment.

## What is in this folder

```
maya-voice-agent/
  README.md        this page
  BUILDLOG.md      the build, one entry per step, newest first
  HANDOFF.md       where it stands and what comes next
  showcase.json    what nicorueda.com reads
  media/web/       pictures of real output
```
