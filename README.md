<h1 align="center">Pulsar Echorec - Magnetic Drum Echo Plugin on Windows 10/11</h1>

<p align="center"><i>Pulsar Echorec recreates the Binson Echorec magnetic drum delay as a VST plugin for Windows. Studio engineers and guitarists use it to add warm, slightly unstable echoes that sit naturally in a mix.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-23a5d5?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Pulsar Echorec on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://highonline46.github.io/pulsar-echorec/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pulsar Echorec

Pulsar Echorec is a delay plugin from Pulsar Audio that models the Binson Echorec, a magnetic drum echo unit from the 1960s that became a signature sound on records by Pink Floyd and other bands. Unlike tape delays or digital echoes, the original drum design keeps its echoes warmer and more diffuse, and Pulsar Echorec borrows that character along with the four playback heads that make overlapping repeat patterns possible.

The plugin runs as a VST, VST3, and AAX insert inside a DAW on Windows, so it slots into the same channel strip as your other effects. It suits tracking sessions where a guitar wants a dependable slap or swell behind it, and mixing sessions where you want the echo to breathe rather than sit flat. It coexists happily with amp simulators, reverbs, and bus compressors, and most users reach for it as their first delay on a mix or as a tracking effect for guitars.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 or AMD Ryzen 5 |
| RAM | 4 GB | 8 GB or more |
| Host | VST3, VST, or AAX compatible DAW | 64-bit DAW with VST3 support |
| Storage | 100 MB free space | 500 MB free space |
| Sample rate | 44.1 kHz | 48 kHz or 96 kHz |

## What It Does

* Recreates the four playback heads of the Binson Echorec drum, letting you route repeats through one or more heads for staggered echo patterns.
* Applies a modeled tube preamp stage to the dry and wet signal, so echoes pick up harmonic saturation instead of staying clean and clinical.
* Lets you adjust motor speed to introduce pitch wobble and drift, mimicking the way a real magnetic drum varies under load.
* Generates swell and sustain effects that blur the line between a delay and an ambient pad.
* Provides independent level and pan controls for each playback head inside the plugin window.
* Syncs delay times to your host tempo so echo patterns lock to the project BPM.
* Saves named presets and recalls them across projects, including any head routing you dialed in.

## Why It's Useful

If you have ever put a tape delay on a guitar and found it too polite, or a digital delay and found it too clean, the magnetic drum model is the middle ground. The four heads let you stack two or three rhythmic echoes without them turning into mush, which is hard to do with a simple single-repeat delay and a knob for feedback.

For mixers working on rock or psychedelic material, the wobble and saturation controls give the echo a place in the arrangement rather than sitting on top of it. Motor speed drift makes the repeats feel human, and the preamp stage keeps them from sounding like a plug-in effect tacked onto the end of the chain.

Live or tracking engineers benefit from the tempo sync and preset recall. You can set up a head pattern once, save it, and load it in the next session without re-dialing by ear. It handles everything from a bright slap to a long ambient wash, and it works just as well on vocals and synths as it does on guitar.

## Getting Started

1. Run the installer and choose the VST3 format, then point it at your DAW's plugin folder if the installer asks.
2. Open your DAW, rescan plugins if needed, and insert Pulsar Echorec on a track that has audio routed to it.
3. Pick a preset from the factory list that matches your source, such as a short slap for guitar or a long swell for ambient pads.
4. Set the delay time either by clicking Sync to lock to the host tempo or by turning the Time knob by hand.
5. Enable one or two playback heads in the head selector row, then play or loop audio through the track to hear the result.
6. Adjust the Mix knob until the echoes sit behind the dry signal, and save the patch as a preset if you want to reuse it.

## Common Tasks

**Set up a tempo-synced guitar delay.** Insert Pulsar Echorec on the guitar track, click Sync in the transport area, and pick a note value such as a dotted eighth. Enable heads 1 and 3 to get a two-tap pattern that follows the project tempo.

**Add tape-style wobble to a clean echo.** Turn up the Motor Speed knob slightly and lower the drum stability until you hear the repeats drift. This works well on vocals and synth pads that need a bit of movement.

**Route a preamp-saturated slap on a snare.** Place the plugin on a snare bus, enable only head 1, set Time to a short value, and raise the Drive knob in the preamp section until the echo thickens. Keep Mix low so the dry snare stays upfront.

**Save a head pattern as a preset.** Dial in your head routing, times, and levels, then click Save As in the preset bar and give it a name. The preset stores the full state, so you can recall the same pattern on a new session.

## FAQ

### Can Pulsar Echorec run inside a DAW as a VST3 plugin?

Yes. It installs as VST3, VST2, and AAX, so it works in most 64-bit Windows DAWs that support those formats, including those that only accept VST3.

### Does the plugin sync its delay times to the host tempo?

Yes. The Sync button ties the delay time to the DAW's tempo and lets you choose note divisions, so patterns stay locked to the project grid.

### Can I use Pulsar Echorec on individual tracks rather than a master bus?

Yes. It runs as an insert effect, so you can place it on a guitar track, a vocal bus, a synth channel, or anywhere else you want echo, and each instance keeps its own settings.

### Does it produce sound without a host DAW running?

No. Pulsar Echorec is a plugin, not a standalone application, so it needs a compatible DAW or host to load it and pass audio through.

## Notes

Pulsar Echorec is developed by Pulsar Audio, and Binson and Echorec are trademarks of their respective owners. This page describes the Windows plugin edition; product names and features are acknowledged for identification only.