<h1 align="center">Vcv Rack - Virtual Modular Synth Environment on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2b8a3e?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Vcv Rack - virtual Eurorack, modular synthesizer, patch cables, VST plugin, synth voice</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vcv Rack on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Button</h2>

<p align="center">
  <a href="https://cachefoxcool.github.io/vcv-rack/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Vcv Rack
​
VCV Rack is a virtual Eurorack modular synthesizer environment by VCV, where you place modules on a rack, connect them with patch cables, and build playable synth voices. It runs standalone and as a VST plugin on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | OpenGL 2.0 capable | Dedicated GPU with OpenGL 3.0 |
| Storage | 500 MB free | 2 GB free for module libraries |
| Audio | WASAPI or ASIO output | Low-latency ASIO interface |

## Recipes

### Recipe 1: Build a basic subtractive voice

Get a sound out of a fresh patch using the default core modules.

1. Right-click the empty rack and choose the VCO from the Fundamental menu.
2. Add a VCF and a VCA next to it, then patch VCO output to VCF input and VCF output to VCA input.
3. Patch the VCA output to the Audio module's left input.
4. Add an ADSR, patch its envelope out to the VCA CV input, and trigger it from the MIDI-CV gate.

**Gotcha:** A VCA with no CV signal stays silent, so confirm the envelope is actually patched before hunting for audio problems.

### Recipe 2: Save and reload a patch

Keep a voice you like and reopen it later without losing cable routing.

1. Click File, then Save As, and choose a name.
2. Set the file type to `.vcv` and pick a patch folder.
3. Confirm the save, then close and reopen Rack.
4. Use File, then Open, and select the `.vcv` file to restore every module and cable.
​
**Gotcha:** Patches that reference third-party modules fail to load cleanly if those plugins are not installed in the same Rack version.
​
### Recipe 3: Route audio to an external interface

Send your patch out through a real sound card with low latency.

1. Open View, then Audio-2, or click the audio module on the top toolbar.
2. Select your ASIO driver from the device dropdown.
3. Set the sample rate to match your interface, then choose buffer size.
4. Patch your final VCA output into the Audio module inputs and confirm meters move.

**Gotcha:** Switching drivers while a patch is running can drop the audio engine, so stop transport and re-arm after any device change.

### Recipe 4: Load a third-party module plugin

Add modules from the VCV Library to a rack.

1. Open the Library menu from the Rack toolbar and log in with your VCV account.
2. Browse or search for a plugin and click Subscribe.
3. Go back to Rack and use Library, then Update plugins to download it.
4. Right-click the rack and pick the new vendor from the module menu.

**Gotcha:** New plugins appear only after a full update cycle completes, and a mid-download Rack restart leaves the plugin marked pending.

### Recipe 5: Use Rack as a VST in a DAW

Run your modular patch inside a host project.

1. Add the VCV Rack VST3 from your DAW's plugin browser to a track.
2. Open the plugin window and build or open a `.vcv` patch.
3. Set the plugin's audio input and output channels to match the track routing.
4. Save the DAW project so the patch state is stored with the session.

**Gotcha:** DAW automation only reaches Rack parameters exposed through the VST host, so map MIDI-CV for control that is not visible there.
​
### Recipe 6: Back up the full module library

Preserve patches and downloaded plugins before a Rack update.

1. Close Rack completely so no plugin files are locked.
2. Open the user folder from the Rack menu to find the Rack2 directory.
3. Copy the `plugins` and `patches` subfolders to a backup drive.
4. After updating Rack, paste the folders back if anything is missing.

**Gotcha:** Backing up while Rack runs can copy half-written plugin binaries, so always close the app first.

## FAQ

### Can I open patches made in Rack 1 inside Rack 2?

Rack 2 migrates most Rack 1 patches, but modules from the older library must be reinstalled through the Library menu before the patch loads without missing-module placeholders.

### Does VCV Rack support MIDI keyboards?

Yes. Add the MIDI-CV module, select your controller in its device list, and patch the CV and gate outputs into your voice. Enable the controller in Windows before launching Rack.

### Where are patches and plugins stored on Windows?

They live in the Rack2 folder under your user documents directory. Use the Rack menu to open that folder rather than navigating manually, since the exact path depends on version.

### Can VCV Rack run without an internet connection?

Yes, once your plugins are downloaded. The Library update step needs a connection, but playback, patching, and saving all work offline.

## Notes

VCV Rack is developed by VCV. Eurorack is a format name used generically. Module names, the VCV Library, and the VST plugin are properties of their respective authors. Windows is a trademark of Microsoft Corporation.

<!-- m:bf339a9e75 -->

