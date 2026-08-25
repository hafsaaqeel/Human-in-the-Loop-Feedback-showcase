# Human-in-the-Loop GUI for Adaptive Orthosis Control

A research prototype exploring **human-in-the-loop control** for a lower-limb rehabilitation
device: a patient reports how a session felt through a touchscreen app, and a rule-based
optimizer on the server side adjusts the device's parameters for the next session in response.

> This was built as part of a research project at Friedrich-Alexander-Universität
> Erlangen-Nürnberg (FAU). The source code is kept in a private repository (research/IP
> considerations); this page describes the system design, my role, and the technical
> decisions behind it. Happy to walk through the code directly — just reach out.

---

## The idea

Traditional rehab devices run on fixed, pre-programmed parameters. This project prototypes a
closed feedback loop instead:

```
patient feedback  →  rule-based optimizer  →  adjusted device parameters  →  next session
```

After each walking session, the patient rates things like comfort, balance, pain, trust,
fatigue, and willingness to continue on a touchscreen interface. That feedback is sent to a
server, which runs an optimization step (pain → assistance level, balance → stiffness,
fatigue → walking speed, etc.) and pushes back adjusted parameters — assistance level,
stiffness, walking speed, support symmetry — before the next round.

There's no physical orthosis attached in this prototype; the loop is fully simulated so the
control logic, UI, and data pipeline can be validated independently of hardware.

## What I built

**Touchscreen client** — a Kivy/KivyMD app designed for patient-facing use on a tablet:
- Accessibility-first: four switchable themes (including high-contrast and a
  deuteranopia-friendly palette), and dedicated simplified feedback flows for
  low-vision, motor-impaired, blind, and cognitive-impairment accessibility modes
- Text-to-speech via the OS's native speech engine rather than a Python TTS wrapper, after
  finding the common Python TTS library's callback handling could hang the host process on
  Windows — a good example of a "boring" infra choice mattering more than it looks
- A local-first data layer: every screen reads from a local SQLite database (so the UI never
  blocks on network latency), while writes go to the server asynchronously in the background
  and are queued for retry if the connection drops mid-session

**Server + optimization loop** — a Flask backend that:
- Persists incoming feedback, immediately acknowledges the client (so the touchscreen app
  never waits on the optimizer), then runs the adjustment logic on a background thread
- Exposes an admin dashboard (session history, trend charts, per-patient views) for the
  research team to monitor how the loop is behaving across many simulated sessions
- Keeps the optimization step deliberately simple and isolated (a transparent, rule-based
  function) so it can be swapped for a real optimizer later without touching the client,
  the API contract, or the loop's plumbing

**State-derivation logic** — a finite-state-machine layer (based on published FSM safety
work for knee orthoses) that classifies the current walking/device state from sensor-style
inputs, kept in the codebase for a possible future phase even though it's not in the
active user-facing flow today.

## Why it's structured this way

A few decisions I'd call out if asked in an interview:

- **Reads and writes are asymmetric on purpose.** Reads always hit local SQLite; writes go
  local-then-remote. That one rule keeps the UI responsive regardless of network conditions,
  at the cost of local/server data briefly diverging — an explicit, documented tradeoff
  rather than an accident.
- **The optimizer is a placeholder by design**, not a stand-in I forgot to finish. It's
  intentionally simple and isolated behind one function boundary so a real optimization
  model can replace it later without a rewrite of the surrounding system.
- **Accessibility wasn't bolted on.** The four feedback flows and theme system exist because
  the actual patient population using a device like this skews toward users who may have
  visual, motor, or cognitive impairments — so it shaped the architecture from the start
  rather than being a later pass.

## Stack

`Python` · `Kivy` / `KivyMD` · `Flask` · `SQLite` · `bcrypt` (auth)

## Status

Research prototype, not a shipped product. No physical hardware is attached — this validates
the software loop, UI/UX, and data model ahead of hardware integration.

---

*Screenshots below show the touchscreen client and the admin optimization dashboard.*

<!-- Drop images into ./screenshots and reference them here, e.g.: -->
<!-- ![Walking feedback screen](screenshots/walking_feedback.png) -->
