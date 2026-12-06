# Per My Last Nerve

A teacher wants to tell a family about a math lesson. Their rough notes start with “If I hear ‘objection’ one more time, I’m going to need a law degree.” The part the family needs is specific. Their student called out “objection” three times while classmates were explaining their answers. The teacher wants help reminding the student to wait their turn.

That fictional example opens instantly in the prototype. Teachers can also type a made-up incident of their own, generate an email on their device, edit the subject and body, and copy the version they want to send.

[Try the demo with fictional details](https://permylastnerve.nicorueda.com/)

![The desktop workspace offers Speak and Type beside an empty email preview.](media/web/home-desktop.webp)

*The first desktop prototype.*

## Status

Live demo for fictional classroom notes

The live writer runs through WebGPU. In one test on an M4 Mac, it took 56 seconds with the model cached to turn a new note about Bryn returning two paintbrushes after art club into a family email. It kept the count, the teacher’s observation, and the reason for the praise. A repeat test also preserved those details when the teacher chose a firmer tone.

Reported incidents proved harder. One draft dropped the teacher’s statement that they hadn’t witnessed a shove and didn’t know whether anyone was hurt. Later checks rejected an unusable result and kept the original notes available for editing. The prototype uses fictional incidents while that work continues. Speak previews a planned voice input.

## Reviewing a draft

The teacher can edit the wording, compare a suggested tone change, and choose whether to accept it. Finish & clear clears the workspace. A copy the teacher has already placed on the clipboard stays under their control.

![The phone view shows the editable fictional math email and its Copy email and Finish & clear buttons.](media/web/review-phone.webp)

*Phone-sized Chrome view of the scripted “objection” example.*

[Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)
