# openEDMDelay

Beat-synced eight-tap delay effect plugin with analog tape, BBD, and lo-fi feedback engines, per-tap shaping, sidechain ducking, shimmer, reverse echoes, and wet-path glitch processing.

[Download latest release](https://github.com/alanmarcero/openEDMDelay-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openEDMDelay](docs/screenshots/preview.png)

## Features

openEDMDelay runs with zero dry-path latency, supports mono and stereo main audio plus an optional sidechain input, and locks to host tempo from 20 to 400 BPM (with an internal 120 BPM fallback).

| Feature | Details |
| --- | --- |
| Eight-tap beat grid | 8 taps over 1 to 16 steps across 16 straight, triplet, and dotted divisions (1/32 to 1/1 dotted, up to 96 beats, capped at 96 seconds), interactive Tap Field editing, and 12 rhythm templates |
| Delay engines and routing | Stereo, Ping Pong, and Mono routing; Digital, Tape, BBD, and Lo-fi feedback characters with 2x oversampled feedback saturation, Drive, Motion, Wobble rate (0.05 to 8.00 Hz), and 5 wobble shapes |
| Feedback and filtering | Feedback (0% to 97%), Decay, Feedback Hold freeze, and feedback High-pass and Low-pass filters with Off, 6, 12, 24, or 48 dB/oct slopes |
| Per-tap shaping and groove | Swing, Shuffle/Broken grooves, Pattern Morph, and per-tap Chance, Ratchets (1 to 8), 12 dB/oct HP/LP filter, color, drive, and target step |
| Diffusion, Shimmer, Reverse, Glitch | Unitary Hadamard stereo diffusion (2 to 30 ms), octave-up Shimmer pitch feedback, tempo-synced WSOLA Reverse echoes, and wet-path Gate, Stutter, or Reverse glitch |
| Sidechain ducking and output | Beat, Input, or Sidechain ducking with Duck rate, Duck hold, and 2-beat scope; Mix, Stereo Width, Stereo Offset (-20 to +20 ms), and Output trim |
| Presets and workflow | 72 factory programs across 12 delay categories, searchable user presets with favorites, Undo/Redo, A/B compare, right-click MIDI CC (0-127), Value menu, and Lock Param |

## Screenshots

Groove & Taps view:

![openEDMDelay Groove and Taps view](docs/screenshots/openEDMDelay-performance.png)

FX & Glitch view:

![openEDMDelay FX and Glitch view](docs/screenshots/openEDMDelay-glitch.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install (Windows x64):

1. Download `openEDMDelay-Windows-x64.zip` (and optionally `SHA256SUMS.txt`) from the [latest release](https://github.com/alanmarcero/openEDMDelay-releases/releases/latest).
2. Extract the formats you use:
   - VST3: copy `openEDMDelay.vst3` to `C:\Program Files\Common Files\VST3`.
   - Standalone: run `openEDMDelay.exe` from any folder.
3. Rescan plugins in your DAW. Set Mix to 100% when placing the plugin on a send or auxiliary return.

Standard plugin folders on other platforms (when using custom builds):

- macOS VST3: `~/Library/Audio/Plug-Ins/VST3` or `/Library/Audio/Plug-Ins/VST3`
- macOS AU: `~/Library/Audio/Plug-Ins/Components` or `/Library/Audio/Plug-Ins/Components`
- Linux VST3: `~/.vst3`

## Platform status

All plugins in this collection are in beta and can change significantly between releases. Windows x64 is the current prebuilt release target. Prebuilt macOS and Linux binaries are not kept up to date in GitHub releases yet. Source code is available at [alanmarcero/openEDMDelay](https://github.com/alanmarcero/openEDMDelay).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
