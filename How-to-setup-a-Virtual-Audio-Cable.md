# How to setup a Virtual Audio Cable (VAC)

## Usecase

You are running the music and MusicBeam on the same machine and want to use the audio output (line-out) rather than the microphone/line-in to power MusicBeam.
A Virtual Audio Cable (VAC) can be used to plug audio device on the same machine together.

## macOS

A great VAC OpenSource tool for macOS is [SoundFlower][SoundFlower]. It's free and easy to setup.

### Setup SoundFlower

Download the latest release here: https://github.com/mattingalls/Soundflower/releases
SoundFlower comes with a easy to use installer for macOS. Just follow the instructions.

Once installed, jump to your mac's sound preferences. You will find two new audio devices. Both a 2 and 64 channel input and output. Make sure you input is set to the **SoundFlower (2ch)**.
![macOS sound preferences](http://www.musicbeam.org/screenshots/soundflower/macOS_sound_preferences.png)

### Audio MIDI Setup

Next you need to bundle your output devices using **Audio MIDI Setup** a util that comes with macOS.
![Audio MIDI Setup](http://www.musicbeam.org/screenshots/soundflower/macOS_andio_midi_setup.png)

You can bundle you output devices by clicking on the **+**-button in the lower left corner followed by clicking **"Create Multi-Output Device"**.
![create multi output device](http://www.musicbeam.org/screenshots/soundflower/macOS_create_multi_output_device.png)

Now you will have to select the devices you want to combine in the newly created multi-output device.
Select the **Build-In Output** and the **SoundFlower (2ch)** and make sure you have **Build-In Output** selected as the master device.
![select devices](http://www.musicbeam.org/screenshots/soundflower/macOS_select_devices.png)

Before you go, make sure to check the output levels for the **SoundFlower (2ch)** device. Simply uncollapse the new multi-output device and make sure all sliders are at maximum.

![adjust volume levels](http://www.musicbeam.org/screenshots/soundflower/macOS_adjust_volume_levels.png)

**That's it!**

_Please keep in mind that you won't be able to use your volume keys on your keyboard for a multi-output device. Which shouldn't matter, since you will probably have a separate mixer connected to your Mac._

[SoundFlower]: https://github.com/mattingalls/Soundflower