<h1 align="center">Haiper AI Pro - AI Video Generation Studio on Windows 10/11</h1>

<p align="center"><i>Haiper AI Pro turns text prompts and still images into short AI video clips on Windows desktops. This page documents requirements, configuration paths, shortcuts, CLI flags and fixes for creators, storyboard artists and editors running client or social previews.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Haiper AI Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sidorov67.github.io/haiper-ai-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#model-comparison">Model Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Haiper AI Pro is a Windows desktop client for prompt-to-video and image-to-video generation. It handles scene setup, model selection, queueing and export locally while inference runs against the configured backend.

### What It Does

Converts a text prompt or a reference still into a short MP4 clip, with controls for duration, motion strength, aspect ratio and seed. Renders are queued, previewed in a scrubber and exported to presets for social formats or client review.

### Who It Is For

Storyboard artists, motion designers, social editors and producers who need fast concept clips without leaving the desktop. Multi-project workspaces and seed history support iterative revision rounds.

### What Ships in the Build

The installer bundles the Pro editor, the `haiper-cli` helper binary, an FFmpeg sidecar for encoding, preset export profiles and a headless render agent for batch jobs.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core x64, SSE4.2 | 8-core x64 (Ryzen 5 / i5 12th gen or better) |
| RAM | 8 GB | 16 GB or more |
| GPU / display | DirectX 11 GPU, 1280x720 | DirectX 12 GPU, 6 GB VRAM, 1920x1080 |
| Storage | 6 GB free (app + cache) | 25 GB SSD for clip cache and exports |
| Render target | 4 s clip at 512x512 | 8 s clip at 1080p, 24 fps |

## Key Features

* **Prompt-to-Video** , generates a short clip from a text prompt with adjustable motion and camera bias.
* **Image-to-Video** , animates a still image while preserving subject layout and framing.
* **Seed Locking** , pins a seed across runs to reproduce or incrementally tweak a shot.
* **Batch Queue** , stacks up to 64 jobs and renders them sequentially or in parallel.
* **Export Presets** , encodes to MP4, WebM or GIF at social and client-review dimensions.
* **Project Workspaces** , stores prompts, references and outputs per project folder.
* **Headless Agent** , runs unattended renders from `haiper-cli` for pipeline integration.
* **Run Logs** , records backend latency, model version and seed for every render.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\HaiperAIPro\config.json` | Per-user application settings and model defaults |
| `%LOCALAPPDATA%\HaiperAIPro\cache\frames` | Intermediate frame cache for in-progress renders |
| `%APPDATA%\HaiperAIPro\projects` | Project workspaces, prompts and seed history |
| `%APPDATA%\HaiperAIPro\logs` | Rotating render and diagnostic logs |
| `%PROGRAMDATA%\HaiperAIPro\presets` | System-wide export presets and encoder profiles |
| `%PROGRAMDATA%\HaiperAIPro\agent` | Headless agent service configuration |

| Setting | Default | Notes |
|---|---|---|
| Default model | Haiper V2 | Selectable per project; see Model Comparison |
| Default duration | 4 s | Range 2 to 8 s depending on model and resolution |
| Output folder | `%USERPROFILE%\Videos\HaiperAI` | Change per project or globally |
| Update channel | Stable | Options: Stable, Beta, Nightly |
| Telemetry | Off | Sends anonymized render timing when enabled |
| Log level | Info | Options: Error, Warn, Info, Debug, Trace |
| Auto-start render agent | Disabled | Registers `haiper-agent` at logon |

## Model Comparison

| Model | Max duration | Max resolution | Typical render time (4 s, 720p) | Best for |
|---|---|---|---|---|
| Haiper V1 | 4 s | 720p | 45 to 70 s | Fast concept passes, low-cost iteration |
| Haiper V2 | 8 s | 1080p | 90 to 140 s | Final social clips, client previews |
| Haiper V2 Turbo | 6 s | 1080p | 40 to 65 s | High-volume batch storyboards |
| Image Animator | 6 s | 1080p | 60 to 95 s | Animating stills and key art |
| Motion Control | 8 s | 720p | 80 to 120 s | Directed camera moves and parallax |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Add prompt to queue | `Ctrl+Enter` |
| Start or pause render queue | `Ctrl+R` |
| Cancel current render | `Ctrl+.` |
| Copy last seed to clipboard | `Ctrl+Shift+C` |
| Paste seed into prompt field | `Ctrl+Shift+V` |
| Toggle preview loop | `Space` |
| Open export dialog | `Ctrl+E` |
| Open logs folder | `Ctrl+Shift+L` |
| Send to system tray | `Ctrl+Shift+M` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--prompt` | string | Text prompt for a one-off render |
| `--image` | path | Reference still for image-to-video mode |
| `--model` | `v1`, `v2`, `v2-turbo`, `animator`, `motion` | Selects the generation model |
| `--duration` | seconds | Clip length in seconds (2 to 8) |
| `--resolution` | `512`, `720`, `1080` | Output resolution tier |
| `--seed` | integer | Locks the deterministic seed |
| `--out` | path | Output file or folder |
| `--json` | none | Emits machine-readable run metadata |

```bash
haiper-cli --prompt "a coastal cliff at dawn, slow drone push" --model v2 --duration 6 --resolution 1080 --seed 42117 --out "%USERPROFILE%\Videos\HaiperAI\cliff.mp4" --json
```

| Exit Code | Meaning |
|---|---|
| `0` | Render completed and file written |
| `2` | Invalid argument or missing required flag |
| `3` | Backend or network failure during generation |
| `4` | Encoder error, check FFmpeg sidecar and output path |
| `5` | Cancelled by user or agent stopped |

## Troubleshooting

### Queue stalls at "Preparing model"

Jobs sit in Preparing model for several minutes with no progress.

1. Confirm outbound access to the configured backend endpoint in Settings > Network.
2. Check `%APPDATA%\HaiperAIPro\logs` for HTTP 4xx or 5xx entries from the render agent.
3. Clear `%LOCALAPPDATA%\HaiperAIPro\cache\frames` if a stale partial frame set blocks new jobs.
4. Switch the update channel to Stable briefly to rule out a Beta model registry mismatch.
5. Restart the render agent from Settings > Agent > Restart.

### Export fails with encoder error

The export dialog reports an encoder failure and produces no file.

1. Verify the output folder is writable and not inside a OneDrive placeholder directory.
2. Lower the resolution tier or duration to rule out a memory limit on the encoder.
3. Reinstall the FFmpeg sidecar via Settings > Maintenance > Repair sidecars.
4. Set log level to Debug, retry once, and attach the log excerpt to a report.
5. Move the output path to a local SSD folder if the previous path was a network share.

### Headless agent runs but writes no file

`haiper-cli` exits `0` yet the target file is missing.

1. Confirm `--out` resolves to an existing folder; the agent does not create missing directories.
2. Check that the seed and model flags match a supported combination.
3. Inspect the `--json` payload for a `skipped` or `deferred` status.
4. Run without `--json` to surface the human-readable path that was actually written.
5. Confirm the Windows service account has read/write on `%PROGRAMDATA%\HaiperAIPro\agent`.

### Preview scrubbing lags on 1080p clips

Playback stutters while dragging the timeline scrubber.

1. Lower preview quality in Settings > Playback to 720p.
2. Confirm hardware decode is enabled and the GPU driver is current.
3. Close other GPU-heavy apps; scrubbing competes for VRAM on 4 GB cards.
4. Clear the frame cache for the current project from Project > Cleanup.
5. Prefer the Motion Control model at 720p for iterative review passes.

## FAQ

### Why does my seed produce a different clip between machines?
Seed reproducibility depends on backend model version, not only the seed value. Check the model version recorded in the run log; a mismatch means different backends or a channel difference between the two machines.

### Can I queue renders without keeping the editor open?
Yes. Enable the auto-start render agent in Settings and submit jobs through `haiper-cli`. The agent processes the queue in the background and writes logs to `%APPDATA%\HaiperAIPro\logs`.

### How do I stop a Batch Queue from filling my SSD?
Set a cache cap under Settings > Storage and a separate output folder on a larger drive. Exported clips and the frame cache are stored independently, so the cache cap does not affect finished exports.

## Notes

Haiper AI Pro is a product of Haiper. Windows, DirectX and OneDrive are trademarks of Microsoft Corporation. FFmpeg is distributed under its respective license. Feature availability and model limits may change between releases; confirm against the version installed on your machine.