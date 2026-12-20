# Privacy policy

**Freelap for Garmin watches** (the Connect IQ app built from this repository)

Effective date: 20 December 2026

## The short version

The app processes your timing data on your watch and nowhere else. It has no
network access, sends nothing to the developer or to anyone else, and the
developer does not collect, receive, store or share any of your data. There
are no accounts, no analytics, no advertising and no third-party services.

## What the app processes

While it runs, the app listens for the Bluetooth Low Energy broadcasts from
your Freelap FxChip BLE and works out your timing from them:

- the crossing times the chip reports for each Freelap transmitter;
- the advertised name and signal strength of chips in range, so it can pick
  the right one;
- the course you set up (distances between transmitters), which it uses to
  turn times into speed, velocity and pace.

All of this happens in the watch's memory, on the watch. Nothing is processed
on a server, because the app never connects to one.

## What the app does not do

- **No network requests.** The app does not ask for the Connect IQ
  communications permission, so it cannot reach the internet.
- **No location.** It does not ask for the positioning permission and does not
  record GPS.
- **No health or sensor data.** It does not read heart rate or other sensors.
- **No personal details.** It never asks for your name, email address, age or
  any other identifying information.
- **No tracking.** No analytics, crash reporting, advertising identifiers or
  telemetry of any kind.
- **No pairing.** The chip broadcasts openly and the watch only listens. The
  app never connects to, or writes anything to, the chip.

## What stays on your watch

The app does not keep your data anywhere the developer can reach. To work, it
keeps a few things on the watch itself, in the app's own storage:

| What | Why | Where it goes |
| --- | --- | --- |
| Your app settings (courses, latency, options, the chip id you typed in) | So you do not have to re-enter them | Stays on the watch; you can change them in Garmin Connect |
| The name of the last chip you chose | So the watch prefers it next time | Stays on the watch; **Forget chip** clears it |
| The last session's splits | So you can export them after the session | Stays on the watch; replaced by the next session |
| Raw chip broadcasts, only if you turn on **Capture mode** | For troubleshooting | Stays on the watch; off by default |

Uninstalling the app removes all of it from the watch.

## Your activity file

When you save a session, the timing is written into the activity like any
other Garmin activity, as FIT developer fields and laps. Like any activity, the
file may also hold what the watch itself records during a session, such as
heart rate from its own sensor; the app does not read or add to that. Your
watch then syncs
that activity to Garmin Connect in the normal way. That sync is done by your
watch and Garmin, under
[Garmin's privacy policy](https://www.garmin.com/privacy/), not by this app.
If you discard the session instead, nothing is written.

## Children

The app collects no personal information from anyone, of any age.

## Changes to this policy

If the app ever starts to handle data differently, this file will be updated
before that version is released, and the effective date above will change.
The history of every change is in this repository.

## Contact

Questions about this policy can be raised as an issue at
<https://github.com/MaximumTrainer/garmin-freelap/issues>.
