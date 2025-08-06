# Workshop Setup Instructions: Sound In Motion

## Table of Contents

- [Downloads](#downloads)
- [OddBalls](#oddballs)
  - [Hardware Setup](#hardware-setup)
  - [Gesture Reference](#gesture-reference)
  - [Ableton Live (all versions)](#ableton-live-all-versions)
  - [SuperCollider](#supercollider)
- [Accelerometer](#accelerometer)
  - [Smartphone & WiFi](#smartphone--wifi)
  - [Android Setup](#android-setup)
  - [iOS Setup](#ios-setup)
  - [Ableton Suite](#ableton-suite)
  - [Ableton Standard / Lite](#ableton-standard--lite)
  - [SuperCollider](#supercollider-1)
- [Kinect Camera Tracking](#kinect-camera-tracking)
  - [Kinect + TouchDesigner (Windows only)](#kinect--touchdesigner-windows-only)
  - [Ableton Suite](#ableton-suite-1)
  - [Ableton Standard / Lite](#ableton-standard--lite-1)
  - [SuperCollider](#supercollider-2)
- [Contact Microphones](#contact-microphones)
  - [Hardware](#hardware)
  - [Ableton Live Suite](#ableton-live-suite)
  - [Ableton Standard / Lite + SuperCollider](#ableton-standard--lite--supercollider)
  - [SuperCollider Notes](#supercollider-notes)

---

## Downloads

- [Download the examples (SoundInMotion v1.1)](https://github.com/inkuele/SoundInMotion/archive/refs/tags/1.1.zip)
- [OddBall Examples for SuperCollider](https://github.com/inkuele/oddball/archive/refs/tags/1.0.zip)

---

## OddBalls

### Hardware Setup

- Connect the OddBall following this tutorial: [Oddball MIDI Setup](https://oddballism.com/en-eu/pages/midi)
- **Windows only**: Open MIDIberry and connect the Oddball as a Bluetooth device. It will appear in MIDIberry.

### Gesture Reference

- [List of gestures and MIDI data](https://docs.google.com/document/d/14L2wokwEkl3OIqeRpiXxA0IOLzT7xJSZx7kKNLflzVw/edit?tab=t.0)

### Ableton Live (all versions)

1. Open project: 
    `OddBall/AbletonLive/OddBall.als` (for Standard or Suite versions, both 11 or 12)
    `OddBall/AbletonLive/OddBall_lite.als` (for Ableton Lite version)
2. In MIDI Preferences, enable *Remote* on OddBall input.
3. MIDI gesture data appears across tracks — unmute/mute to hear gestures.

### SuperCollider

1. Open: `OddBall/SC/main.scd`
2. Execute the code.
3. Use toggles to enable/disable sounds.

**Extras in `MidiUtilities` folder:**

- MIDI Recorder: Record OddBall sessions.
- MIDI Playback: Replay recordings.
- MIDI Simulator: Simulate OddBall data without device.

---

## Accelerometer

### Smartphone & WiFi

Make sure **smartphone** and **laptop** are connected to the **same WiFi** network.

### Android Setup

- Download: [Sensors20SC App (APK)](https://f-droid.org/repo/org.sensors2.osc_11.apk)
- Enable *Accelerometer* and *Send Data*
- In the app settings, set **Host IP** to your laptop’s IP address.

### iOS Setup

- [Zigsim App (free)](https://apps.apple.com/us/app/zig-sim/id1112909974)
  - Zigsim sends OSC messages as `/ZIGSIM/[your-phone-id]/accel`
  - Use a tool like *Protokol* to verify address
  - Update `[route]` object in Max patch accordingly, for example: [route /ZIGSIM/YOUR-PHONE-ID/accel]

- [TouchOSC (paid)](https://hexler.net/touchosc)
  - [mk1 version (cheaper)](https://apps.apple.com/de/app/touchosc-mk1/id288120394)
  - [mk2 version (newer)](https://apps.apple.com/de/app/touchosc/id1569996730)
  - OSC format differs in mk2

---

### Ableton Suite

- Depending on which smartphone app you use and which Ableton version you have:
  - Android with sensor2osc: `Accelerometer/accelorometer11_sensor2osc.als` or `Accelerometer/accelorometer12_sensor2osc.als`
  - iOS with Touchosc: `Accelerometer/accelorometer11_touchosc.als` or `Accelerometer/accelorometer12_touchosc.als`
  - iOS with ZIGSIM: `Accelerometer/accelorometer11_zigsim.als` or `Accelerometer/accelorometer12_zigsim.als`

- If using Zigsim: update `[route]` object with correct OSC address
- Track 1 shows OSC monitor (check for data)
- Track 2 processes data:
  - Yellow light = activity
  - Device `SM OSC Receiver v2` should use port `9001`

- Play "Main Soundtrack 1", then "Main Soundtrack 2"
- Open "Tables" for LPF and other controllers

---

### Ableton Standard / Lite

1. Install & configure [AbletonOSC](https://github.com/ideoforms/AbletonOSC/?tab=readme-ov-file)
2. Open project: `Accelerometer/accelorometer Project/accelerometer_lite.als`
3. Setup:
   - Python environment
   - Install required Python libraries
4. Parameters controlled:
   - Track 1, Device 1 → Knobs 1 & 2
   - Track 2, Device 1 → Knob 1
5. Confirm AbletonOSC is running (check for `AbletonOSC: Listening on port 11000`)
6. Run `python data_processing.py`
7. Activate Sensors2OSC on phone
8. Move phone to control filter cutoff

---

### SuperCollider

1. Open: `Accelerometer/SC/main.scd`
2. Run code inside `s.waitForBoot`
3. Use plot command
4. Select and reset sound

---

## Kinect Camera Tracking

### Kinect + TouchDesigner (Windows only)

- Connect Kinect to computer
- Install TouchDesigner
- Open: `Camera tracking/frame-difference_granular.toe`
- Click red frame & select Kinect sensor
- You should see live video from Kinect

---

### Ableton Suite

- Open: `Camera tracking/AbletonLive/cameraTracking Project/cameraTracking11.als` or `Camera tracking/AbletonLive/cameraTracking Project/cameraTracking12.als`
- you should now receive data from TouchDesigner

---

### Ableton Standard / Lite

1. Setup virtual MIDI driver:
   - **macOS**: Use IAC Driver
   - **Windows**: Install [LoopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)

2. Open: `Camera tracking/frame-difference_granular.toe`
3. Select Kinect sensor
4. Open: `Camera tracking/AbletonLive/cameraTracking_lite Project/cameraTracking_lite.als`

---

### SuperCollider

- Open: `Camera tracking/frame-difference_granular.toe`
- Select Kinect sensor
- In `Camera tracking/SC/`, try:
  - `granulator.scd`: granular synth
  - `FMsynth.scd`: FM synth

---

## Contact Microphones

### Hardware

- Use external sound card
- Plug contact mic into mic input 1
- Adjust preamp gain to avoid clipping

---

### Ableton Live Suite

- Open: `ContactMic/Ableton/contactMic11.als` or `ContactMic/Ableton/contactMic12.als`
- Track 1: check incoming audio
- Track 2: Envelope Follower controls synth

#### Example with triggering

- Open: `ContactMic/Ableton/contactMic11_triggering.als` or `ContactMic/Ableton/contactMic12_triggering.als`
- now the incoming sound can trigger an event. set the threshold depending on your taste and usage

---

### Ableton Standard / Lite + SuperCollider

1. [Install SuperCollider](https://supercollider.github.io/downloads)
2. [Install Git](https://git-scm.com/downloads)
3. Install Quarks: `JITLibExtensions`, `SenseWorld`

4. Open: `ContactMic/SC/main.scd`
5. Run code inside `s.waitForBoot`

#### Virtual MIDI Setup

- **macOS**: Use IAC Driver  
- **Windows**: Use [LoopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)

- Set virtual port name in `data_processing.scd`, line 10

---

### SuperCollider 

- Choose sound in GUI
- Use NdefMixer and plots
- Check `synthdefs_noreverb.scd` and `data_selection.scd` for mappings

---
