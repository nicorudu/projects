# Build log: Maya

Newest first, one entry per build step.

## Step 6 · The checks, and what is still unproven

Verified on 2026-12-16. An authenticated model check passed. A generated caller held a four-turn live test in an isolated database and left one contact, one booking, one check-in task and one simulated confirmation, in about 84 seconds. Browser checks ran at desktop and phone sizes, a simulated microphone test passed, and a Linux install with a database integrity and backup check passed. 66 automated tests cover the rules.

Still untested: native Windows and macOS startup, a physical microphone and speaker, a production deployment, real carrier calls and real texts.

## Step 5 · The phone line

Maya can answer a Twilio number. Webhooks are signed and checked. The caller presses 1 to agree to texts, and the call streams to the same voice bridge at phone quality. Transfers go to the team, and confirmation texts wait in an outbox that a worker sends. The carrier switches default to off, and no phone number is connected yet.

## Step 4 · Live voice in the browser

A server-owned bridge links the browser microphone to the OpenAI Realtime API, so keys never reach the page. It handles playback marks and cuts off the model's speech when the caller interrupts. The browser sends 24 kHz audio and the phone path converts 8 kHz audio. One bridge serves both.

## Step 3 · Seven tools and a strict text-consent rule

The model can only call seven restricted tools: save a contact, get openings, book a visit, ask permission to text, request a callback, transfer to the team and end the call. A text goes out only when the caller's yes is on record, and the check reads that record, not what the model says. A finished call leaves a record with the contact, the booking, the task and the text.

![Ben Carter's call record with the booking, the check-in task and the simulated text confirmation](media/web/call-record.webp)

![A simulated confirmation text to Ben Carter, with the STOP opt-out](media/web/messages.webp)

## Step 2 · Guided practice: Ben and Jess

A scripted rehearsal lets me play the caller before any live voice exists. Maya greets, asks questions, checks openings and books. I answer with preset lines or type my own. It runs the whole flow with no model and no phone.

![The guided practice call with Maya, with preset replies below](media/web/practice-call.webp)

## Step 1 · The workspace, the store and the roles

The first layer is a dashboard on FastAPI with a SQLite store. Each location is its own tenant with its own hours and copy, and there are owner and staff roles. The overview shows recent calls, contacts, bookings and open tasks, with a test call button. Front-desk tasks such as a check-in sit in a list, and staff can mark a guest arrived or schedule a callback. The calendar is the source of truth, with CSV and calendar-file exports.

![The workspace overview for one location](media/web/overview.webp)
