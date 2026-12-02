# RuedaTV

Our living room TV's own home screen: the week's shared family calendar, the weather, a square that shows sketches sent from a phone, a reminders list, and a dock of streaming apps in their brand colors. It goes light at sunrise and dark at sunset, and plays a RuedaTV intro every time the TV turns on.

<a href="https://youtu.be/8oNfE3YpHss"><img src="https://i.ytimg.com/vi/8oNfE3YpHss/maxresdefault.jpg" width="720" alt="Watch the video: Claude HACKED &amp; Fixed My UGLY Roku TV!"></a>

[Watch the video](https://youtu.be/8oNfE3YpHss) · [Make one for your TV](https://nicorueda.com/ruedatv)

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
| Privacy | No private links, names or tokens in the code. They go straight to the TV, and a privacy check runs before every commit. |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

## Built on Free My TV

RuedaTV is my take on [Free My TV](https://github.com/simbasjungles/free-my-tv) by simbasjungles (MIT license), which does the hard part: swapping the TV's home screen safely, with one setting to undo it. RuedaTV adds the web home screen, the intro and the sketch and reminders relay.

## Make one for your TV

The installable version is the public fork, [nicorudu/free-my-tv](https://github.com/nicorudu/free-my-tv), with its [setup guide](https://github.com/nicorudu/free-my-tv/blob/main/RUEDATV.md). [nicorueda.com/ruedatv](https://nicorueda.com/ruedatv) has the three Claude Code prompts from the video. My ongoing work happens in a private repository.
