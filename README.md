# Pomodoro Timer

A clean, single-file Pomodoro timer that runs entirely in the browser — no build step, no dependencies, no server.

## Features

- **Focus / short break / long break** modes with a progress ring and live countdown
- **Automatic flow**: after a focus session it starts the right break (long break after every 4th focus session), then returns to focus
- **Adjustable durations** for all three modes, saved in `localStorage`
- **Session history**: today's completed sessions are logged and persisted per day
- **Cycle dots** showing progress toward the next long break
- **Sound alert** (WebAudio beep) when a session ends — no audio files needed
- **Tab title countdown**, so you can see the remaining time at a glance

## Usage

Open `index.html` in any modern browser, or serve it statically:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

Click **Start** to begin a 25-minute focus session. Use the mode buttons to switch manually, **Reset** to restart the current mode, and the duration inputs to tune the timers to your liking.

## How it works

Everything lives in `index.html`: the layout and styles plus a small self-contained script. State (durations, today's log) is stored in `localStorage`, so your settings survive a reload. The timer uses `setInterval` with a 1-second tick; the ring is an SVG circle whose `stroke-dashoffset` is updated from the remaining fraction.

## License

MIT — do whatever you like with it.
