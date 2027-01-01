# Handy Voice Dictation on a Snapdragon X NPU: I Built My Own with Claude Code

> Handy is a free speech-to-text app, but on Windows ARM64 it only uses the CPU. Claude Code built me one for the Snapdragon NPU: 84 s of speech in 1.4 s.

Source: https://exitcode0.net/posts/handy-speech-to-text-snapdragon-npu-claude-code/
Author: Tom Cocking (https://tomcocking.com)
Published: 2027-01-01
Updated: 2027-01-01
Tags: claude-code, snapdragon-x, npu, windows-on-arm, speech-to-text, handy, parakeet, onnx-runtime, qnn, local-ai


My laptop has a neural processor in it, and nothing I'd installed was using it. It's an HP OmniBook 5 with a Snapdragon X Plus, and the Hexagon NPU inside is the bit that earns the Copilot+ name. Then I installed [Handy](https://github.com/cjpais/Handy), a free, open-source dictation app. Hold a key, talk, and it types what you said into whatever window you're in. All of it runs on the laptop, which looked like an ideal job for the NPU. It uses the CPU.

Handy is also the listening half of my [Claude Code voice control setup](https://exitcode0.net/posts/claude-code-voice-control-windows/). It has an official Windows ARM64 build, and that build is CPU-only. So on Christmas Day I asked Claude Code this:

> "Do you think that if we pulled the source we could build our own version to work with the NPU of this laptop?"

About three hours later it was transcribing on the NPU, and the laptop had been asleep for an hour and a half of that. Within two hours of that, I found out the first version had been quietly binning whole sentences.

> **The short version:** my build runs NVIDIA's Parakeet v3 speech model on the Hexagon NPU through ONNX Runtime and Qualcomm's QNN provider. On battery, 84 seconds of speech takes 1.4 seconds instead of 14. Accuracy is within about 0.3 percentage points of the CPU. It's my daily dictation app now. There's no download: this is a write-up of what's possible, with the numbers.

## Is it worth using the NPU?

Both engines ran the same model, Parakeet TDT 0.6B v3, on the same recordings:

| Clip | CPU, plugged in | NPU, plugged in | CPU, on battery | NPU, on battery |
|---|---|---|---|---|
| 4 s | 0.23 s | **0.09 s** | 0.54 s | **0.10 s** |
| 11 s | 0.66 s | **0.11 s** | 1.58 s | **0.13 s** |
| 84 s | 6.1 s | **1.1 s** | 14.0 s | **1.4 s** |

Plugged in and dictating one sentence, you'd struggle to notice. On battery the CPU takes more than twice as long and the NPU hardly slows down, and that's where I use a laptop. The NPU version also used about 1% of the processor time the CPU one did.

I took those timings before the accuracy fix further down, which slows long clips a little. Afterwards it ran at about 45 times real time on battery. Handy's log from my first few days has 15 clips in it: 132 seconds of audio, 3 seconds of transcribing.

I haven't measured battery drain. Less CPU work ought to help, but I don't have a number, so I'm not claiming one.

## Who did what

I set the direction and tested it with my own voice. Claude Code did the typing. My main instruction was:

> "We can always scrap the NPU work if it's not providing a streamlined benefit. Just get on with it all."

It installed the build tools, pulled Handy's source, downloaded Qualcomm's NPU version of the model and wrote a standalone benchmark before it touched the app. It also built the CPU engine with compiler flags tuned for this chip, to see if that was the cheaper win. It made no useful difference, so we dropped it.

The NPU engine came to 733 lines of Rust in one new file, plus small edits around it. Handy is a Tauri app that already runs speech recognition in a separate worker process, so there was a sensible place to plug in a second engine.

### The route that needed Windows test-signing

There was a shorter path. Handy's engine already contains code for the Hexagon NPU, switched off. Turning it on means signing the NPU files yourself and putting Windows into test-signing mode, which loosens driver security for the whole laptop.

I wasn't doing that for a dictation app. Qualcomm's QNN provider for ONNX Runtime needed no driver or security changes. It compiled the model for this exact chip in 2 minutes 40 seconds, once, and it loads in a second or two after that.

## The first build was fast, and it was dropping sentences

The first build passed everything I'd have thought to try. Five clips, clean text, silly speeds. Claude reported it ready and opened it on my screen.

I wasn't ready to test it, so I asked whether it could check its own work:

> "If you have a way to benchmark and check for resilience?"

It downloaded [LibriSpeech](https://www.openslr.org/31/), a set of recordings with known transcripts, strung the clips into one to two minute dictations and scored both engines through the real app. This is percentage of words wrong:

| Test | NPU, first build | NPU, fixed | CPU |
|---|---|---|---|
| Long dictation, 14 speakers | **16.4%** | 1.9% | 1.6% |
| Long dictation, 12 other speakers | not tested | 2.2% | 2.1% |
| 50 short sentences | not tested | 1.1% | 0.9% |

One word in six. On the sample clips it had looked perfect.

The NPU version of the model takes a fixed 13-second window. Given only a short stretch of audio, Parakeet sometimes returns nothing at all for several seconds of clear speech. The fix looks for stretches that have sound but no words, and runs those again. A second check throws away impossible bursts of text, for when the model gets stuck in a loop and invents a phrase.

I've [been caught by confident agent output before](https://exitcode0.net/posts/verify-claude-code-subagent-research-haiku/), and this is the same lesson with a compiler attached. A handful of good demos told me nothing. Ask for a score against known answers.

It also took some abuse: 300 transcriptions in a row, silence, loud noise, and having its process killed halfway through a job. No text was lost in that last one. Handy picks the clip up on the CPU and stays there until you restart it.

## Then I said "NPU" to it

My first live dictation into an app built to use the NPU:

```text
I said:   I'm testing handy NPU here.
It typed: I'm testing handy MBU here.
```

"NPU" was already in Handy's Custom Words list. It turned out our engine told Handy it was handling that list, then ignored it, so nobody was. Claude ported the missing feature and added a sound-alike rule for abbreviations. It ran my saved recordings through again, and "MBU" came out as "NPU".

The cost is that if I ever need to say "MPU", I'll get "NPU". I can live with that.

## Making it look different

By this point I had two apps called Handy with the same pink icon and no way to tell which one was running. So mine went cyan, and the hand got a chip to sit on.

![Handy's original icon, a white cartoon hand on a pink rounded square, next to the new one, the same hand on a cyan processor chip with pins, followed by the matching small tray icons in cyan](https://exitcode0.net/images/handy-speech-to-text-snapdragon-npu-claude-code-icons.jpg)

![The Handy NPU settings window with a cyan logo reading handy NPU, the transcribe shortcut set to Ctrl + Space, and a footer showing the Parakeet TDT 0.6B v3 model beside a small badge that reads Model not loaded](https://exitcode0.net/images/handy-speech-to-text-snapdragon-npu-claude-code-app.jpg)

The badge in the footer is the useful part. It says **Running on NPU** or **Running on CPU** once the model loads, so a silent fallback can't hide.

## Before you do the same

- **Something like this already exists.** While writing this up I found [OpenWritr](https://github.com/trsdn/openwritr-windows), an open-source dictation app for Windows on ARM that runs the same Parakeet model on the Snapdragon X Elite's NPU, and it's in the Microsoft Store. I haven't tried it. If you want NPU dictation without building anything, start there.
- **You own the updates.** Official Handy updates don't include my changes, so update checks are off, and I miss security fixes until I rebuild. An earlier version of the patch applied cleanly to Handy's latest code and built. The current one hasn't had that test.
- **It's one laptop.** The model is compiled for this NPU. Snapdragon X Plus, 32 GB of RAM, Windows 11.
- **The accuracy test is people reading aloud in English.** Your mic, accent and kitchen will score differently.
- **I haven't tested** closing the lid halfway through a dictation.

If you'd rather run speech to text on a server for the whole house, my [Wyoming Whisper Docker Compose guide](https://exitcode0.net/posts/wyoming-whisper-docker-compose/) is the easier project.

## The NPU finally has a job

I didn't write a line of the Rust. I've still got a native ARM64 app with an NPU engine in it, built for one person and one laptop, and it's what I dictate with every day. If the numbers had come back flat I'd have deleted the lot and lost an evening.

## Or just hand this page to your agent

There's no repo to clone, but an agent can work from the decisions and the mistakes. Paste this into Claude Code on the laptop itself:

```text
Read https://exitcode0.net/posts/handy-speech-to-text-snapdragon-npu-claude-code/
and set up an NPU build of Handy for this laptop.

First tell me which NPU I have, whether Handy or OpenWritr already supports it, and
how much disk space and which build tools this needs. Wait for my go-ahead before
installing anything. Don't turn on Windows test-signing or change Secure Boot.
Benchmark the CPU first, on mains and on battery, so we know if it's worth it.
Build into its own folder and leave my installed Handy alone. Before you call it
finished, score word errors against a public dataset with known transcripts, on
clips longer than a minute, and show me the NPU and CPU figures side by side.
```

The page gives it the route that worked, the one to avoid, and the 13-second window that will bite it. Only you know your chip, your microphone and the odd words you say all day, so have that list ready.

Then dictate the commit message. Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/handy-speech-to-text-snapdragon-npu-claude-code/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
