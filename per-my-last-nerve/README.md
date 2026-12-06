# Per My Last Nerve

Per My Last Nerve is for teachers who are fed up with a rough day and hate having to turn what they feel into a parent-friendly email. They say what they actually mean, in their own words, and it rewrites that into a professional email for the family: the facts, what happened, and what the teacher needs from home, with the venting left out.

A teacher wants to tell a family about a math lesson. Their rough notes start with “If I hear ‘objection’ one more time, I’m going to need a law degree.” The part the family needs is specific. Their student called out “objection” three times while classmates were explaining their answers. The teacher wants help reminding the student to wait their turn.

That fictional example opens instantly in the writing desk. Teachers can also type a made-up incident of their own, generate an email on their device, edit the subject and body, and copy the version they want to send.

[Try the demo with fictional details](https://permylastnerve.nicorueda.com/)

![The writing desk: "What happened?" over a folded paper plane, equal Speak and Type actions, and three fictional examples with the teacher's recap shown.](media/web/desk-desktop.webp)

*The writing desk. Each fictional example switches between the teacher's recap and the family email it becomes.*

## Status

Live demo for fictional classroom notes, with an optional account page

The live writer runs through WebGPU. In one test on an M4 Mac, it took 56 seconds with the model cached to turn a new note about Bryn returning two paintbrushes after art club into a family email. It kept the count, the teacher’s observation, and the reason for the praise. A repeat test also preserved those details when the teacher chose a firmer tone.

Reported incidents proved harder. One draft dropped the teacher’s statement that they hadn’t witnessed a shove and didn’t know whether anyone was hurt. Later checks rejected an unusable result and kept the original notes available for editing.

The writer now keeps the facts, the family’s requested action and the teacher’s offer as separate parts, so a family conversation and an optional meeting can appear in the same email. On the Mac, with the model cached, two fictional incidents kept the direction, the impact, the fact that no one was hurt, the family conversation and the choice to meet (55 and 52 seconds). An update that only shares praise added no requests. A firmer tone now changes only the request and the invitation, so the subject, the facts and the teacher’s edits stay word for word.

On the public site, a clean browser downloaded the model and drafted a fictional incident in 197 seconds. With the model cached, a second recap in different words took 70 seconds, and its facts and family request survived a firmer tone. Neither run sent the note anywhere.

The demo stays fictional while work on reported incidents and unclear notes continues. Speak previews a planned voice input.

## Typing a recap

![Type your recap: a "What happened?" box, Warm, Neutral and Firm tones, and a note that the writer runs on the device after a one-time download of about 880 MB.](media/web/composer-desktop.webp)

## Reviewing a draft

The teacher can edit the wording, compare a suggested tone change, and choose whether to accept it. Finish & clear clears the workspace. A copy the teacher has already placed on the clipboard stays under their control.

![The phone view shows the editable fictional math email, the tone choices, and its Copy email and Finish & clear buttons.](media/web/review-phone-desk.webp)

*Phone-sized Chrome view of the scripted “objection” example.*

## Accounts

An optional [Account page](https://permylastnerve.nicorueda.com/account/) offers email sign-in and registration through Clerk. The writing desk works without an account and loads nothing from the sign-in service. Accounts don't save drafts, and leaving the desk with a recap open offers to clear it first.

[Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)
