<h1 align="center">Toontrack Ezplayer Pro - MIDI Pattern Browser for Windows 10/11</h1>

<p align="center"><i>Toontrack Ezplayer Pro is a desktop tool for browsing, auditioning, and playing back MIDI pattern files. It gives drum programmers and songwriters a fast way to flip through large libraries of grooves and fills without loading them into a DAW one at a time.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1668b0?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Toontrack Ezplayer Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://nodestackhawk01.github.io/toontrack-ezplayer-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Toontrack Ezplayer Pro

Toontrack Ezplayer Pro is a MIDI pattern browser and playback utility made by Toontrack, the Swedish company behind EZdrummer, Superior Drummer, and the EZbass line. Unlike a full drum sampler or sequencer, it focuses on one job: letting you find, hear, and organize MIDI grooves quickly so you can drag the right one into your session. It also differs from a plain file explorer because it understands MIDI structure, so it can loop a clip, change its tempo, and audition several parts at once.

It was built for the practical work of writing songs with sampled drums. On Windows 10 and 11 it reads standard `.mid` files, scans whole folders of patterns, and previews them through your audio interface or an attached drum instrument. Most people run it alongside a DAW such as Reaper, Cubase, Studio One, or Logic through a virtual MIDI or drag-and-drop route, and it happily coexists with Toontrack's own drum plugins if you use those.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Network | Any DirectX-compatible display; no internet after activation | Dedicated audio interface with ASIO driver |
| Storage | 200 MB free for the app | 1 GB free plus space for your MIDI library |
| Audio / MIDI | Windows default audio via WASAPI or MME | ASIO interface or virtual MIDI loopback to a drum plugin |

## What It Does

* Browses folders of MIDI files and lists each pattern with its name, length, and track count so you can scan a library at a glance.
* Plays back any selected pattern through your audio device, looping it continuously so you can judge the feel before committing.
* Changes playback tempo on the fly without altering the underlying file, so a groove written at 96 BPM can be checked at 130 BPM.
* Auditions multiple drum parts together, letting you stack a kick pattern, a snare layer, and a hi-hat part to hear a combined feel.
* Drags a pattern directly into a DAW timeline or onto a track, where it lands as a standard MIDI clip.
* Adjusts feel and swing settings on preview playback to test how a straight pattern sounds with a shuffled timing.
* Keeps a favorites or quick-access list so patterns you use often stay within reach across sessions.

## Why It's Useful

Drum MIDI libraries grow fast. Between Toontrack packs, third-party groove collections, and your own saved patterns, it is easy to end up with thousands of `.mid` files whose names tell you almost nothing. Opening each one in a DAW to hear it takes a dozen clicks and a full project load. Ezplayer Pro collapses that into a single click per pattern, so auditioning a hundred candidates feels like flipping through records instead of waiting on file dialogs.

The tempo and feel controls solve a subtler problem. A groove that sounds wrong at the tempo it was written might be exactly right at your song's tempo, or with a bit of swing added. Because the player retimes and re-feels the pattern during preview, you can judge fit before you ever place a note. That saves the cycle of importing, nudging, deleting, and trying again that eats up writing time.

It also removes a risk that comes with big sample libraries: hunting for the right file by folder name and guessing. When you can hear every candidate in order, you are far less likely to settle for the first usable loop or to duplicate a pattern you already own elsewhere in your collection.

## Getting Started

1. Download the installer from the Toontrack product page, run it, and complete activation with your Toontrack account credentials.
2. Launch Ezplayer Pro and open the audio settings to choose your ASIO driver or Windows audio device, then set the output channels and confirm you hear a test click.
3. Point the browser at your MIDI library using the add-folder button, then let it scan so the pattern list populates.
4. Select any pattern from the list and press play to confirm sound reaches your speakers or headphones.
5. Drag one pattern into a blank DAW track to verify the drag-and-drop handoff works with your host before you start a real session.

## Common Tasks

**Audition a whole groove pack quickly.** Add the pack's folder to the browser, then click each entry in the list and let the loop play. The player advances through patterns without stopping, so you can mark the keepers as you go.

**Test a pattern at your song's tempo.** Select the pattern, set the BPM field to your project tempo, and press play. The preview retimes the clip live, letting you hear whether it still fits.

**Build a combined drum part from separate files.** Load a kick pattern into one part and a snare or hat pattern into another, then start playback. The player stacks them so you hear the composite feel before dragging either piece into the DAW.

**Send a groove straight to a track.** Drag a pattern from the browser list onto a MIDI or instrument track in your DAW. It arrives as a standard clip at the host's current tempo.

## FAQ

### Does Ezplayer Pro come with its own drum sounds?

No, it is a browser and playback host, not a sampler. It sends MIDI out to whatever instrument you route it to, which is usually a drum plugin or your DAW's built-in kit.

### Can I use it without a Toontrack drum library installed?

Yes. The player works with any MIDI files on your disk regardless of which vendor made them. Toontrack libraries integrate naturally, but they are not required.

### Will dragging a pattern into my DAW change its timing?

The clip lands at your host's tempo grid, and any feel or swing you set in the preview is baked into the dragged MIDI where applicable. Check the result in your DAW before deleting the original file.

### How does it handle very large MIDI collections?

The folder scan indexes each file and lists patterns without loading the whole library into memory at once. Very large collections may take a moment on first scan, but browsing afterward stays responsive.

## Notes

Toontrack, EZdrummer, Superior Drummer, and Ezplayer are trademarks of Toontrack Music AB. This page describes the Windows build of the product; features and system requirements may change between releases, so check the vendor's official page for the current version.