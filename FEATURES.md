# Mamba Audio — Feature Inventory

## Overview
System-wide Windows audio DSP application. Captures audio from any running application via WASAPI loopback, processes through a hybrid serial/parallel DSP chain, and outputs to any playback device. No driver install, no admin required.

HEAVILY INSPIRED BY ViPER4ANDROID..

---

## System Architecture

| Component | Technology |
|-----------|-----------|
| DSP Engine | C++20 native DLL (mamba_dsp.dll) |
| Audio Capture | WASAPI loopback (NAudio) |
| Audio Playback | WASAPI (NAudio) |
| Sample Format | float32 interleaved stereo [−1, 1] |
| Sampling Rate | 44100 / 48000 Hz |
| Presets | JSON files (`.mamba`), save/load/delete |
| Session Persistence | Auto-save to `%LOCALAPPDATA%\MambaAudio\last_session.json` |

---

## What Makes Mamba Unique

| **Hybrid serial/parallel chain** 
| **System-wide** 
| **No driver / no admin** (except for VB Audio installation)
| **Real-time LUFS normalization**
| **Headphone crossfeed** | (Bauer 3-preset)
| **OS support** | Windows 10/11 |

---
## UNIQUE PROCESS CHAIN IMPLEMENTATION:
Bass processors heavily compress or clip the low end, which pushes the compressor/limiter inside the bass effect. Running it in parallel (wet-only mix) preserves the original dynamic attack of the dry signal while layering the processed effect underneath. This avoids pumping, muddiness, and loss of transient detail, especially important for kick drums and percussion that share the low frequency range. Reverb is also parallel for similar reasons. It prevents the reverb tail from being re-processed by later serial effects (like Clarity and LUFS), keeping the ambience natural rather than artificially boosted. This implementation also largly preserves the original panning effect of a song instead of making it sound like mostly 1 channel (provided specific mods are in use).

---



## Getting Started — Setup Guide

### Prerequisites
1. Install the **Mamba** application via the provided installer.
2. Install **VB-CABLE Virtual Audio Driver** (included). The installer may briefly appear unresponsive, this is normal; allow it to complete.

### First-Time Configuration
1. Launch the Mamba application
2. Select your headphone or speaker output from the **Audio Output Device** dropdown in the top bar
   Ensure Loopback Source in the bottom bar is set to **CABLE Input (VB-Audio Virtual Cable)**
3. Load the **Music** preset from the preset dropdown and click **Load** (or confingure yourself)
4. Open a music source. YouTube, Spotify, or any media application
5. Click **App Router** to open the Windows volume mixer settings
6. For your target application (web browser, Spotify, etc.), press **APP ROUTER** in the top bar which opens windows sound settings, set the target's output device to **CABLE Input (VB-Audio Virtual Cable)**
7. Play audio. Mamba will capture the loopback stream and process it through the DSP chain

### Adjusting the Sound
- Use the per-effect toggles to enable/disable individual processors
- Adjust EQ bands, bass gain, clarity, reverb, and other parameters to taste
- The processing chain processes all audio passing through the virtual cable

### Returning to Normal (Disabling)
1. Click the **Power** toggle off to bypass DSP processing, playing audio normally
OR
1. Open **App Router** again and switch the target application's output device back to its default device
2. Audio will play without any Mamba processing
