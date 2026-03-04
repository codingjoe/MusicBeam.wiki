# MusicBeam Usage Guide

MusicBeam is a multi-platform application that transforms a video projector into a simulated RGB laser light show. It listens to audio input in real-time, detects beats, and renders reactive light effects on a projector screen.


## Table of Contents

- [Installation & Setup](#installation--setup)
- [Getting Started](#getting-started)
- [User Interface Overview](#user-interface-overview)
- [Beat Detection](#beat-detection)
- [Beat Interaction Reference](#beat-interaction-reference)
- [Effects](#effects)
  - [0 - Blackout](#0--blackout)
  - [1 - Strobe](#1--strobe)
  - [2 - Scanner](#2--scanner)
  - [3 - Moonflower](#3--moonflower)
  - [4 - RGB Spot](#4--rgb-spot)
  - [5 - Derby](#5--derby)
  - [6 - Snowstorm](#6--snowstorm)
  - [7 - LaserBurst](#7--laserburst)
  - [8 - Polygon](#8--polygon)
  - [9 - Spinner](#9--spinner)
  - [A - Raindrops](#a--raindrops)
- [Random Mode](#random-mode)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Settings Management](#settings-management)
- [Stage & Display Setup](#stage--display-setup)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)


## Installation & Setup

### Option 1: Download a Pre-Built Release

Pre-built releases for Windows, macOS, and Linux are available at [musicbeam.org](http://www.musicbeam.org). Download the archive for your platform, extract it, and run the application directly.

### Option 2: Run from Source in Processing

1. Install [Processing](https://processing.org/download/).
2. Open the Processing IDE and install the required libraries:
   - Go to **Sketch > Import Library... > Add Library...**
   - Search for and install **ControlP5**
   - Search for and install **Minim**
3. Open `MusicBeam/MusicBeam.pde` in the Processing IDE.
4. Press the **Play** button to launch the application.

> **Note:** MusicBeam works best with a second display (projector) connected. The control window appears on your primary monitor, while the light show renders full-screen on the second display. If no second screen is detected, MusicBeam will warn you and offer a debug mode with an 800x600 windowed stage.


## Getting Started

1. **Connect your audio source.** MusicBeam reads from your system's mono line-in input. Make sure music is playing through an input that the application can detect.
2. **Connect a projector** as a second display. The stage renders on the second screen in full-screen with a black background, using additive blending to simulate real laser beams.
3. **Launch MusicBeam** from Processing.
4. **Select an effect** by clicking its name in the control window or pressing its keyboard shortcut (`0`-`9`, `a`).
5. **Adjust parameters** by clicking the **EDIT** button next to the active effect to expand its settings panel.


## User Interface Overview

The control window is laid out as follows:

| Area | Description |
|------|-------------|
| **Beat Board** (top-left) | Real-time waveform display showing audio level and detected beats |
| **Min Level** (vertical slider) | Minimum audio level threshold for beat detection |
| **Beat Delay** (below board) | Sensitivity/cooldown for beat detection (10-1000 ms) |
| **Random** (top-right) | Toggle random effect cycling on/off |
| **Random Time** | Seconds between random effect switches (1-60 s) |
| **Next Effect** | Manually advance to the next random effect |
| **Effect List** | Radio buttons for all 11 effects, with keyboard shortcut labels |
| **EDIT** | Opens the settings panel for that effect |
| **RND** | Toggles whether an effect is included in random rotation |
| **Effect Settings** (lower-left) | Parameter sliders and toggles for the selected effect |
| **Settings Buttons** (bottom) | Default Settings / Load Settings / Save Settings |


## Beat Detection

MusicBeam uses the **Minim** audio library to analyze incoming audio and detect four types of beats:

| Beat Type | Description | Waveform Color |
|-----------|-------------|----------------|
| **Hat** | Hi-hat / high-frequency hits | Green |
| **Snare** | Snare drum hits | Blue |
| **Kick** | Kick drum / bass hits | Pink |
| **Onset** | General energy peak | White |

When no beat is detected, the waveform displays in **cyan**.

Three indicator boxes labeled **H**, **S**, and **K** light up in real-time when hat, snare, or kick beats are detected.

### Beat Detection Settings

| Control | Range | Default | Description |
|---------|-------|---------|-------------|
| **Beat Delay** | 10-1000 ms | 200 ms | Cooldown between beat detections. Lower values = more sensitive |
| **Min Level** | 0-1 | 0.1 | Minimum audio level threshold. Beats below this level are ignored. Auto-adjusts if the threshold is too high or too low relative to the audio signal |


## Beat Interaction Reference

The tables below provide a quick overview of how each effect responds to beat types and the manual trigger key.

### Effects by Beat Type

This table shows what happens in each effect when a specific beat type is detected. A **"-"** means the effect does not respond to that beat type.

| Effect | Hat | Snare | Kick | Onset/Peak |
|--------|-----|-------|------|------------|
| **Strobe** | Flash (if enabled) | Flash (if enabled) | **Flash (default ON)** | **Flash (default ON)** |
| **Scanner** | Auto hue cycle (when all 4 coincide) | Auto hue cycle (when all 4 coincide) | Auto hue cycle (when all 4 coincide) | Auto hue cycle (when all 4 coincide) |
| **Moonflower** | - | - | **Jump to random position; cycle hue +120 deg** | - |
| **RGB Spot** | Jump to new position (if enabled) | Jump to new position (if enabled) | **Jump to new position (default ON)** | **Jump to new position (default ON)** |
| **Derby** | Cycle hue (when >=2 beats coincide) | Movement trigger; cycle hue (when >=2 coincide) | Movement trigger; cycle hue (when >=2 coincide) | Movement trigger; cycle hue (when >=2 coincide) |
| **Snowstorm** | - | Cycle hue +60 deg (with kick) | Cycle hue +60 deg (with snare) | - |
| **LaserBurst** | - | Cycle hue +1 | **Spawn dot pair; cycle hue +1** | - |
| **Polygon** | - | Cycle hue +120 deg (with kick) | Cycle hue +120 deg (with snare) | - |
| **Spinner** | Swap colours (if enabled) | - | **Pulse size (if enabled)** | - |
| **Raindrops** | Spawn drop (Music mode) | Spawn drop (Music mode) | Spawn drop (Music mode) | - |

> **Blackout** does not respond to any beats.

### Manual Trigger (`t` key)

Hold the **`t`** key to manually fire an effect's trigger action, independent of beat detection. This is useful for testing effects or adding manual accents during a performance.

| Effect | Manual Trigger Action |
|--------|-----------------------|
| **Strobe** | Fires a strobe flash |
| **Moonflower** | Jumps to a random position |
| **RGB Spot** | Jumps to a new random position with a new color |
| **LaserBurst** | Spawns a burst of dots from the center |

All other effects do **not** respond to the manual trigger.

> **Tip:** The `t` key must be **held down** and triggers continuously while pressed. It stops when released. This gives you direct, tactile control over flash timing.


## Effects

MusicBeam includes 11 built-in effects. Each effect reacts to the music via beat detection. Select an effect by pressing its keyboard shortcut or clicking its name in the effect list.

### 0 - Blackout

**Key:** `0`

Turns off all output (black screen). Use this to quickly cut the light show.

No configurable parameters.


### 1 - Strobe

**Key:** `1`

A classic strobe light effect that flashes the screen white or in a chosen color.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Manual Trigger | Button | - | - | Press to fire strobe manually |
| Hat | Toggle | on/off | off | Trigger on hi-hat beat |
| Snare | Toggle | on/off | off | Trigger on snare beat |
| Kick | Toggle | on/off | on | Trigger on kick beat |
| Peak | Toggle | on/off | on | Trigger on onset/peak |
| Frequency | Slider | 10-30 Hz | 28 Hz | Strobe flash frequency |
| Hue | Slider | 0-360 | 0 | Color hue |
| A (Auto Hue) | Toggle | on/off | on | Automatically cycle hue continuously |
| BW | Toggle | on/off | on | Black & white mode (ignores hue) |

**Arrow keys:** LEFT/RIGHT adjusts the Frequency slider.

> **Note:** Strobe is excluded from random rotation by default.


### 2 - Scanner

**Key:** `2`

Simulates a laser scanner with rotating and dissolving cross-hair lines moving through 9 animation phases (rotating, dissolving, and joining patterns). Renders in two colors separated by 120 degrees.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Weight | Slider | 0-100 | 20 | Line thickness |
| Speed | Slider | 0-1 | 0.3 | Animation speed |
| Hue | Slider | 0-360 | 0 | Primary color hue |
| A (Auto Hue) | Toggle | on/off | on | Cycle hue on beat |


### 3 - Moonflower

**Key:** `3`

Renders a classic moonflower light pattern, with a ring of 10 dots orbiting a center dot and a second counter-rotating ring of 5 dots. Jumps to random positions on kick beats.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Radius | Slider | 0-variable | auto | Pattern radius |
| Speed | Slider | 0.01-0.99 | 0.5 | Movement speed |
| Bi-Color | Toggle | on/off | on | Show second ring in a complementary color |
| Hue | Slider | 0-360 | 0 | Primary color |
| A (Auto Hue) | Toggle | on/off | on | Cycle hue +120 deg on kick beat |
| BW | Toggle | on/off | off | Black & white mode |


### 4 - RGB Spot

**Key:** `4`

Projects a colored spot at a random position, mirrored to the opposite side. On each trigger, it jumps to a new position with a new random color (from 6 hues at 60 degree intervals). The previous spot fades out.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Manual Trigger | Button | - | - | Manually trigger a spot jump |
| Hat | Toggle | on/off | off | Trigger on hat beat |
| Snare | Toggle | on/off | off | Trigger on snare beat |
| Kick | Toggle | on/off | on | Trigger on kick beat |
| Peak | Toggle | on/off | on | Trigger on peak |
| Speed | Slider | 0.01-1 | 0.3 | Delay between triggers |
| Radius | Slider | 0-1 | 0.3 | Spot size (fraction of screen) |


### 5 - Derby

**Key:** `5`

Simulates a classic derby DJ light with rotating rows of dots in elliptical patterns, rendered in two colors.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Weight | Slider | 0-200 | 80 | Dot size |
| Speed | Slider | 0-1 | 0.5 | Rotation speed |
| Points | Slider | 1-10 | 4 | Number of light points |
| Mirror | Toggle | on/off | on | Mirror pattern horizontally |
| Hue | Slider | 0-360 | 0 | Primary color |
| A (Auto Hue) | Toggle | on/off | on | Cycle hue on beat |


### 6 - Snowstorm

**Key:** `6`

A grid of randomly-sized dots scrolling horizontally across the screen.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Size | Slider | 50-200 | 80 | Dot size range |
| Speed | Slider | 0.01-1 | 0.3 | Horizontal scroll speed |
| Hue | Slider | 0-360 | 0 | Color |
| A (Auto Hue) | Toggle | on/off | on | Cycle hue +60 deg on kick+snare |
| BW | Toggle | on/off | on | Black & white mode |


### 7 - LaserBurst

**Key:** `7`

On each kick beat, spawns pairs of dots (180 degrees apart) that burst outward from the center. The entire field of dots rotates continuously.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Size | Slider | 10-100 | 30 | Dot diameter |
| Speed | Slider | 0.01-1 | 0.3 | Burst expansion speed |
| Rotation Speed | Slider | 0-1 | 0.3 | Field rotation speed |
| Inverse | Toggle | on/off | off | Dots travel inward instead of outward |
| Hue | Slider | 0-360 | 0 | Color |
| A (Auto Hue) | Toggle | on/off | on | Cycle hue on kick/snare |
| BW | Toggle | on/off | on | Black & white mode |


### 8 - Polygon

**Key:** `8`

Draws a rotating polygon with alternating colored edges and white vertex dots.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Weight | Slider | 0-100 | 20 | Line thickness and vertex dot size |
| Edges | Slider | 4-20 | 8 | Number of polygon edges |
| Rotation Speed | Slider | -1 to 1 | 0.3 | Rotation speed and direction |
| Hue | Slider | 0-360 | 0 | Primary color |
| A (Auto Hue) | Toggle | on/off | on | Cycle hue +120 deg on kick+snare |

**Arrow keys:** LEFT/RIGHT adjusts the Rotation Speed (+/-0.05).


### 9 - Spinner

**Key:** `9`

Two spinning arcs positioned 180 degrees apart, with optional pulsing on kick beats.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Weight | Slider | 1-100 | 20 | Arc stroke weight |
| Size | Slider | 200-max | 75% of max | Arc diameter |
| Speed | Slider | -45 to 45 | 7.5 | Rotation speed and direction |
| Gap | Slider | 0-180 | 90 | Arc gap angle |
| Hue | Slider | 0-360 | 50 | Primary arc color |
| Hue2 | Slider | 0-360 | 300 | Secondary arc color |
| BW | Toggle | on/off | off | Black & white mode |
| Dual Colours | Toggle | on/off | on | Use two different colors |
| Swap Colours | Toggle | on/off | off | Swap colors on hat beat |
| Pulse | Toggle | on/off | off | Size pulses on kick beat |

**Arrow keys:**
- LEFT/RIGHT: adjust Size
- UP/DOWN: adjust Speed (+/-1)
- CTRL: toggle BW mode


### A - Raindrops

**Key:** `a`

Random colored circles appear at random positions and fade away.

| Control | Type | Range | Default | Description |
|---------|------|-------|---------|-------------|
| Raindrops/Sunrays | Toggle | on/off | off (Raindrops) | **Raindrops:** dots appear full-size and shrink. **Sunrays:** dots grow then shrink |
| Music/Auto | Toggle | on/off | on (Music) | **Music:** beats spawn drops. **Auto:** drops spawn automatically at set density |
| Fadespeed | Slider | 1-10 | 5 | How quickly drops fade |
| Density | Slider | 1-10 | 5 | How often auto drops appear |
| BW | Toggle | on/off | on | Black & white mode |


## Random Mode

Random mode automatically cycles through effects at a configurable interval.

1. **Enable** the **Random** toggle in the top-right corner of the control window.
2. Set the **Random Time** slider to control how many seconds each effect plays before switching (1-60 seconds, default 20).
3. Use the **RND** toggle next to each effect to include or exclude it from the rotation.
4. Click **Next Effect** to manually skip to the next random effect.

> **Note:** The Strobe effect is excluded from random rotation by default for safety reasons.


## Keyboard Shortcuts

### Effect Selection

| Key | Action |
|-----|--------|
| `0` | Activate Blackout |
| `1` | Activate Strobe |
| `2` | Activate Scanner |
| `3` | Activate Moonflower |
| `4` | Activate RGB Spot |
| `5` | Activate Derby |
| `6` | Activate Snowstorm |
| `7` | Activate LaserBurst |
| `8` | Activate Polygon |
| `9` | Activate Spinner |
| `a` | Activate Raindrops |

### Effect Control

| Key | Action |
|-----|--------|
| `t` (hold) | Manual trigger: fires the active effect's trigger (Strobe flash, RGB Spot jump, LaserBurst burst, Moonflower jump) |

### Per-Effect Arrow Keys

| Effect | Key | Action |
|--------|-----|--------|
| Strobe | LEFT / RIGHT | Decrease / increase frequency |
| Polygon | LEFT / RIGHT | Decrease / increase rotation speed |
| Spinner | LEFT / RIGHT | Decrease / increase size |
| Spinner | UP / DOWN | Increase / decrease speed |
| Spinner | CTRL | Toggle black & white mode |


## Settings Management

MusicBeam can save and load all effect parameters.

| Button | Action |
|--------|--------|
| **Default Settings** | Resets all parameters to the bundled factory defaults |
| **Load Settings** | Opens a file dialog to load a previously saved `.musicbeam.ser` file |
| **Save Settings** | Opens a file dialog to save all current settings to a `.musicbeam.ser` file |

All slider values, toggle states, and control positions are persisted. This is useful for preparing presets for different venues or music styles.


## Stage & Display Setup

- **Normal mode:** The stage renders full-screen on your second display (the projector) using the P2D renderer with additive blending on a black background.
- **Debug mode:** If no second screen is detected, MusicBeam can run in an 800x600 windowed mode with a frame rate overlay.
- **Additive blending:** Colors blend additively, simulating how real laser beams combine. Overlapping beams become brighter and shift in color.

### Tips for Best Results

- Use a **dedicated projector** as a second screen aimed at a wall, ceiling, or stage area.
- Ensure the room is **dark** for the best visual impact. The black background means only the light effects are visible.
- Position the projector so the beam covers the desired performance area.
- Use a **quality audio input** for reliable beat detection. Adjust the **Beat Delay** and **Min Level** sliders to fine-tune sensitivity for different music genres and volume levels.


## Troubleshooting

| Issue | Solution |
|-------|----------|
| **No audio input detected** | Ensure your system has an active audio input device. MusicBeam reads from mono line-in. Check your OS audio settings. |
| **No second screen warning** | Connect a projector or second monitor. Alternatively, accept the debug mode to run in a windowed stage. |
| **Beat detection too sensitive** | Increase the **Beat Delay** slider and/or raise the **Min Level** threshold. |
| **Beat detection not responsive** | Decrease the **Beat Delay** slider and/or lower the **Min Level** threshold. Ensure audio input volume is adequate. |
| **Effects look dim** | The additive blending works best in a dark room. Increase the projection brightness on your projector if available. |
| **Settings not saving** | Ensure you have write permissions in the directory where you're saving the `.musicbeam.ser` file. |


## Contributing

MusicBeam is written in Processing, a Java-based language that is designed to be accessible even without prior coding experience. If you want to create new effects or contribute improvements, see the [README](README.md) for setup instructions.


*MusicBeam v2.7.1 by Johannes Hoppe. Licensed under the MIT License.*
