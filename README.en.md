# kindle-eink-dashboard

[中文](README.md) | **English**

Turn an old Kindle (tested on Paperwhite 3 / 7th gen) into a **WeRead reader + Mac-driven e-ink
dashboard**: it boots into WeRead by default; create a `weread_stop` flag and reboot to get the
dashboard instead — the Mac renders a page → pushes it over the LAN → the Kindle writes the
framebuffer directly. Auto-refreshes every 5 minutes and sleeps in between to save power.

> This repo is also a [ZCode/Claude Skill](SKILL.md): every pitfall from the build
> (LanguageBreak jailbreak, the eips stretching black box, framework interference, RTC wake
> paths, OTA blocking, …) is documented as a reusable playbook.

## What you get

- Full 1072×1448 screen, correct orientation, undistorted grayscale
- WeRead starts by default, reconnects Wi-Fi on its own, live weather on the sleep screen
- Dashboard content = one HTML page on your Mac (clock/date/weather/todos); edits appear within 5 minutes
- The display path bypasses `eips` entirely (its scaling behavior is the project's biggest pitfall — see SKILL.md)

## Quick start

### 0. Requirements

- Kindle Paperwhite 3 (other 7th-gen+ devices need your own verification)
- Firmware ≤ 5.16.2.1.1 (LanguageBreak jailbreak window — **do not update**)
- Already jailbroken with [LanguageBreak](https://github.com/notmarek/LanguageBreak), hotfix installed
  (procedure and pitfalls: [SKILL.md, phase one](SKILL.md))

### 1. On the Mac

```bash
pip3 install Pillow numpy
# Render the dashboard with Chrome and convert it to a raw fb frame
scripts/render_dashboard.sh
# Serve it (offers dash.raw for download)
python3 -m http.server 8899 --directory render
# Keep rendering (optional)
scripts/render_dashboard.sh --loop
```

### 2. On the Kindle

Copy `scripts/emergency.sh` to the root of the device's USB partition (the jailbreak bridge runs it
on every boot). With `/mnt/us/weread/run.sh` deployed it boots into WeRead, otherwise it falls back
to the dashboard. `render/final_emergency.sh` is a compatible copy of the same deployment source.

### Switching modes

- **Default**: boot into WeRead; relaunched at most 4 times within 3 minutes to break crash loops.
- **Back to dashboard**: `scripts/kindle-flag.sh set weread_stop`, eject, unplug, reboot.
- **Back to WeRead**: `scripts/kindle-flag.sh clear weread_stop`, eject, unplug, reboot.
- `start_koread` still works as a one-shot forced entry and clears `weread_stop`.
- `dashboard_stop` is the kill switch: while it exists, neither UI auto-starts.

### 3. Custom content

Edit `dashboard/dashboard.html` (clock/date/weather/todos are plain HTML). The Mac re-renders
within 5 minutes; the Kindle picks it up on its next fetch.

## Key design: why write the framebuffer directly

On PW3/5.16, `eips -g img.png` **non-uniformly stretches images to 1448×1448** before writing the
framebuffer, producing the bizarre "right orientation, vertically complete, horizontally zoomed and
cropped" picture; and the framework (system UI) keeps getting resurrected by events and rewriting
fb state. This repo instead:

1. Renders raw frames on the Mac in the fb's real format (8bpp grayscale, row stride 1088, 1072×1448 logical)
2. On the device: `cat dash.raw > /dev/fb0` + `fbink -f -s` to trigger the refresh
3. `initctl stop framework` before every refresh cycle to eliminate interference

Display content is 100% decided by the Mac — deterministic and iterable online.

## Files

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Full playbook + pitfall cheat sheet (readable as AI skill or by humans) |
| scripts/png2raw.py | PNG → fb raw converter |
| scripts/emergency.sh | On-device boot script: WeRead default, dashboard fallback, launch guard, crash cleanup |
| scripts/render_dashboard.sh | Mac render pipeline |
| render/weread-pw3/ | WeRead PW3 adaptation sources, Wi-Fi reconnect, weather sleep screen |
| dashboard/dashboard.html | Dashboard page template |

## License

MIT
