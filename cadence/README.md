# Cadence

An instrumental, AI-style generative music player for iPhone and Android that
listens to your heart rate.

Cadence composes and synthesizes music **entirely on device** – no streaming, no
samples, no cloud, no lyrics. Pick one of three modes, optionally connect a heart
rate source, and the music adapts while you meditate, work or exercise.

| Mode | Purpose | Character |
| --- | --- | --- |
| **Calm** | Meditation, breathing, wind-down | Slow drones and pads, sparse bells, long reverb |
| **Focus** | Studying, deep work | Warm lo-fi arpeggios, soft bass, gentle percussion |
| **Move** | Exercise | Driving beat, pumping bass, energetic arps |

Heart rate can be used in two ways:

- **Match** – the music follows your measured heart rate.
- **Guide** – the music steers you towards the ideal heart-rate zone for the
  selected mode (slower and sparser when you are above the calm target, more
  driving when you are below the exercise target).

## Architecture

```
lib/                        Flutter app (UI, audio output, heart-rate sources)
Cadence composes and synthesizes music **entirely on device** – no streaming, no
samples, no cloud, no lyrics. Pick one of three modes, optionally connect a heart
rate source, and the music adapts while you meditate, work or exercise.

| Mode | Purpose | Character |
| --- | --- | --- |
| **Calm** | Meditation, breathing, wind-down | Slow drones and pads, sparse bells, long reverb |
| **Focus** | Studying, deep work | Warm lo-fi arpeggios, soft bass, gentle percussion |
| **Move** | Exercise | Driving beat, pumping bass, energetic arps |

Heart rate can be used in two ways:

- **Match** – the music follows your measured heart rate.
- **Guide** – the music steers you towards the ideal heart-rate zone for the
  selected mode (slower and sparser when you are above the calm target, more
  driving when you are below the exercise target).

## Architecture

```
lib/                        Flutter app (UI, audio output, heart-rate sources)
  audio/
    engine_isolate.dart     Render isolate + EngineHost (UI-side handle)
    engine_messages.dart    Commands / audio blocks / snapshots
    audio_engine.dart       PCM streaming into flutter_soloud's buffer stream
    spectrum.dart           Goertzel spectrum for the visualizer
  hr/                       BLE, HealthKit/Health Connect and manual sources
  state/app_state.dart      Session + settings orchestration
  ui/                       Screens and painted widgets
packages/cadence_engine/    Pure-Dart generative music engine (no Flutter)
  lib/src/
    theory/                 Scales, diatonic chords, voiced chords, Markov progressions
    composition/            Bar-by-bar composer (layers, motifs, arrangement energy)
    synthesis/              Voice pool, wavetables, oscillators, effects
    render/song_engine.dart Real-time scheduler + audio renderer
    control/                Heart-rate model and continuous tempo clock
    mode/                    Mode profiles and policies
```

### Generative engine

The engine is a small real-time synthesizer and composer:

1. **Harmony** – a weighted Markov chain over scale degrees (different matrices
   per mode) chooses one chord per bar. Chords are stacked diatonic thirds and
   voiced with smooth voice leading.
2. **Layers** – pad, drone, bass, arpeggio, pluck melody (motif-based) and drums.
   Probability, register and velocity of each layer depend on the mode and the
   current arrangement energy.
3. **Phrase evolution** – energy follows a slow sinusoidal arc plus the
   heart-rate-driven intensity, so the arrangement breathes instead of looping.
4. **Synthesis** – a fixed pool of reusable voices: polyBLEP saw/square,
   Karplus–Strong plucks, FM bells, state-variable filters, noise percussion,
   Freeverb-style reverb and a ping-pong delay, finished with a soft limiter.
5. **Real-time rendering** – 4096-frame stereo blocks are rendered in a
   background isolate and appended to SoLoud's PCM buffer stream. Backpressure
   is explicit: a full buffer rejects writes, so the app keeps a few blocks
   queued and renders more on demand.

### Heart-rate adaptation

- Readings are smoothed with a time-based exponential moving average (4 s time
  constant) to remove beat-to-beat noise.
- Maximum heart rate uses the Tanaka estimate: `208 − 0.7 × age`.
- Tempo and intensity targets are clamped per mode and slewed (10 BPM/s) so the
  groove never jumps.
- The beat clock is continuous: tempo changes never reset the beat phase.

## Getting started

Requirements: Flutter 3.50+ (Dart 3.14+), Xcode for iOS, Android SDK for Android.

```bash
flutter pub get
(cd packages/cadence_engine && dart pub get)

flutter run            # on a connected device or simulator
```

Tests:

```bash
flutter test                          # app + isolate round-trip tests
(cd packages/cadence_engine && dart test)   # music theory, composer, HR model, renderer
```

Audition the engine without a phone (writes WAV files):

```bash
cd packages/cadence_engine
dart run tool/render_demo.dart 20   # 20 s per mode -> build/demo/*.wav
```

### iOS

- `ios/Runner/Info.plist` contains Bluetooth and Health usage descriptions and
  the background modes `audio` and `bluetooth-central`.
- `ios/Runner/Runner.entitlements` enables HealthKit; it is wired into the Xcode
  project via `CODE_SIGN_ENTITLEMENTS`.
- Set your development team in Xcode, then run on a device. Heart-rate straps
  need real Bluetooth hardware (not the simulator).
- If a plugin does not provide a Swift package, install CocoaPods and let
  Flutter generate the `Podfile` (`cd ios && pod install`).

### Android

- `minSdk` 28, `compileSdk` 37 (required by the Health Connect client library),
  AGP 9.x / Gradle 9.x.
- `AndroidManifest.xml` declares Bluetooth scan/connect, Health Connect heart
  rate read and wake-lock permissions, plus the Health Connect rationale
  activity.
- On Android 9–13 the Health Connect app must be installed for the Health
  source. Android 12+ asks for Bluetooth permission at runtime; on Android 11
  and older, Location must be allowed for Bluetooth scanning.

## Privacy
