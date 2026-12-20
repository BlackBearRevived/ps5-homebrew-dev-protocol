# Driving the console through Remote Play

Read this page only when a question cannot be answered by the app's log, klog,
ShadowMount, or a picture drawn by a PC build
([FAST_CYCLES.md](FAST_CYCLES.md)). The managed cycle does not need Remote
Play. This page is for an agent that has desktop control (computer use) and
must see or operate the console itself.

## When it is worth it

| Question | Why logs are not enough |
| --- | --- |
| Does controller input reach the app? | The `input` stage needs a real button press on the console. |
| What does a system dialog say? | An error dialog (for example `CE-…`) can block the screen while the app log is silent. |
| Does the app draw on the console what the PC build draws? | Only for a rendering difference that the PC picture cannot show. |
| What is on screen before a launch? | To confirm an idle state when `ps5-console.py titles` is ambiguous. |

Feel, motion, latency, and sound remain a person's call: Remote Play changes
all four. Hand them over as [RUNBOOK.md](RUNBOOK.md) describes.

## Rules

Everything in the runbook's console boundary applies. In addition:

- **One stream per console.** Take a screenshot of the desktop before starting
  anything. If a chiaki-ng stream window already exists, it is someone's
  session, possibly your own from earlier. Reuse your own, and do not take over
  anyone else's without asking. Starting a second session fails with
  "Remote Play on Console is already in use" and can drop the live one.
- **Lock.** Watching an idle home screen needs no lock. Hold the console lock
  for any input that launches, closes, or changes what runs, and for the whole
  run whose screen you are judging.
- **No input to an ambiguous screen.** Screenshot, decide, press one button,
  screenshot again. Never press through a dialog you have not read. Never open
  Settings, and never accept an update, sign-in, or account prompt.
- **Leave the console awake.** When the stream ends, chiaki-ng may ask what to
  do with the console. Choose to disconnect only. Rest mode or power-off ends
  every service the next run needs.
- **Evidence stays out of context.** Save screenshots under
  `results/<run>/` with the step in the name (`before-launch.png`,
  `after-input.png`). Describe a picture in one line in the milestone record,
  not in prose.

## Starting a stream

The console must already be registered in chiaki-ng by its owner, and have a
nickname. Registering is a person's job: it needs the console's PIN.

```powershell
& 'C:\Program Files\chiaki-ng\chiaki.exe' stream <nickname> <ps5-ip>
```

This opens the stream window directly, without the host list. Wait for a
console frame (not the connecting spinner) before acting on what you see.
Connection errors are in `%APPDATA%\Chiaki\Chiaki\log\chiaki_session_*.log`.
Read the newest file before reconnecting.

## Sending input

chiaki-ng maps the keyboard to the controller while its stream window has
focus.

- **Focus first, in the same action.** A desktop-control agent's own window
  usually takes focus back between tool calls. Click the stream window's title
  bar and send the keys in one batch, then take a screenshot in that batch.
  Keys sent without the click go to the wrong window.
- **One button at a time**, with a short pause, then a screenshot.
- **Read the mapping, don't guess it.** Open the mappings in chiaki-ng's
  settings once and write them in the project's `.local/ENVIRONMENT.md`.
  Mappings that have been confirmed on the default configuration:

| Button | Key |
| --- | --- |
| Cross | `Return` |
| Square | `\` |
| Triangle | `c` |
| L1 | `2` |
| R1 | `3` |

A wrong key is a stray input to the console, so confirm any button not listed
before you use it.

## Classifying what you saw

A screenshot is `visual evidence` in the runbook's escalation order. It shows a
state at one moment. It does not prove stability, timing, or that a later frame
is the same. A stream that is black, frozen, or still connecting makes the
observation `inconclusive`, not `failed`. If the stream drops during a run,
record that, and don't reconnect in the middle of the run being judged.
