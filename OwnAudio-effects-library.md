# Audio Effects Library

A comprehensive collection of real-time audio effects for C# applications. This library provides high-quality digital signal processing effects suitable for music production, audio processing, and sound design.

## Effects Overview

### Chorus
Creates a rich, shimmering effect by mixing the original signal with multiple delayed copies that are modulated by low-frequency oscillators.

**Parameters:**
- `Rate` (0.1 - 10.0 Hz): LFO modulation speed
- `Depth` (0.0 - 1.0): Modulation intensity
- `Mix` (0.0 - 1.0): Dry/wet signal balance
- `Voices` (2 - 6): Number of chorus voices

**Default Settings:** Rate=1.0Hz, Depth=0.5, Mix=0.5, Voices=3  
Creates a moderate chorus effect with gentle modulation, producing a fuller, wider sound typical of 80s synthesizers.

---

### Compressor
Dynamic range processor that reduces the volume of loud sounds and can boost quieter sounds, evening out the overall dynamics.

**Parameters:**
- `Threshold` (0.0 - 1.0): Level where compression begins
- `Ratio` (1.0 - 100.0): Compression amount (N:1)
- `AttackTime` (1 - 1000 ms): Response speed to volume increases
- `ReleaseTime` (1 - 2000 ms): Response speed to volume decreases
- `MakeupGain` (0.0 - 10.0): Output level compensation

**Default Settings:** Threshold=0.5, Ratio=4.0, Attack=100ms, Release=200ms, Makeup=1.0  
Provides moderate compression with 4:1 ratio, suitable for evening out vocals or instruments without obvious pumping.

---

### Delay
Echo effect that creates delayed repetitions of the input signal with controllable feedback and mixing.

**Parameters:**
- `Time` (> 0 ms): Delay time in milliseconds
- `Repeat` (0.0 - 1.0): Feedback amount
- `Mix` (0.0 - 1.0): Dry/wet signal balance

**Default Settings:** Depends on constructor parameters  
Creates echo effects ranging from short slap-back delays to long, atmospheric repeats with natural high-frequency damping.

---

### Distortion
Overdrive effect that adds harmonic saturation and soft clipping for guitar-like distortion tones.

**Parameters:**
- `Drive` (1.0 - 10.0): Input gain/distortion amount
- `Mix` (0.0 - 1.0): Dry/wet signal balance
- `OutputGain` (0.1 - 1.0): Output level compensation

**Default Settings:** Drive=2.0, Mix=1.0, OutputGain=0.5  
Produces moderate overdrive similar to a tube amplifier being pushed, with smooth soft clipping and appropriate output compensation.

---

### DynamicAmp
Adaptive volume control that automatically adjusts signal levels while preserving dynamics and preventing over-amplification.

**Parameters:**
- `targetLevel` (-20.0 - 0.0 dB): Target RMS level
- `attackTime` (≥ 0.001s): Volume increase response time
- `releaseTime` (≥ 0.001s): Volume decrease response time
- `noiseGate` (0.0 - 1.0): Minimum signal threshold
- `maxGain` (> 0.0): Maximum amplification limit

**Default Settings:** Target=-9dB, Attack=0.2s, Release=0.8s, NoiseGate=0.005, MaxGain=1.2  
Provides gentle automatic level control, boosting quiet signals to a comfortable listening level while protecting against excessive amplification.

---

### Enhancer
Harmonic exciter that emphasizes high-frequency content through filtering and nonlinear processing.

**Parameters:**
- `mix` (0.0 - 1.0): Amount of processed signal
- `cutFreq` (Hz): High-pass filter cutoff frequency
- `gain` (amplification factor): Pre-saturation gain
- `sampleRate` (Hz): Audio system sample rate

**Default Settings:** Mix=0.2, CutFreq=4000Hz, Gain=2.5  
Adds subtle brightness and presence to audio by enhancing harmonics above 4kHz, similar to classic analog enhancers.

---

### Equalizer
10-band parametric equalizer with peaking filters for precise frequency shaping.

**Parameters:**
- `band` (0-9): EQ band index
- `frequency` (20 - 20000 Hz): Center frequency
- `q` (0.1 - 10.0): Bandwidth (Q factor)
- `gainDB` (-12.0 - +12.0 dB): Boost/cut amount

**Default Settings:** All bands at 1kHz, Q=1.4, Gain=0dB  
Neutral frequency response with moderate Q settings suitable for musical EQ adjustments.

---

### Flanger
Jet-like sweeping effect created by mixing the signal with a very short, modulated delay.

**Parameters:**
- `Rate` (0.1 - 5.0 Hz): LFO speed
- `Depth` (0.0 - 1.0): Modulation depth
- `Feedback` (0.0 - 0.95): Amount of feedback
- `Mix` (0.0 - 1.0): Dry/wet balance

**Default Settings:** Rate=0.5Hz, Depth=0.8, Feedback=0.6, Mix=0.5  
Creates classic jet-plane flanging with moderate sweep speed and strong feedback for pronounced comb filtering effects.

---

### Overdrive
Tube-style asymmetric saturation with tone control for warm, musical distortion.

**Parameters:**
- `Gain` (1.0 - 5.0): Input drive amount
- `Tone` (0.0 - 1.0): Tone control (0=dark, 1=bright)
- `Mix` (0.0 - 1.0): Dry/wet balance
- `OutputLevel` (0.1 - 1.0): Output volume

**Default Settings:** Gain=2.0, Tone=0.5, Mix=1.0, Output=0.7  
Provides warm tube-style overdrive with balanced tone and moderate drive, suitable for blues and rock tones.

---

### Phaser
Sweeping phase shift effect using cascaded all-pass filters modulated by an LFO.

**Parameters:**
- `Rate` (0.1 - 10.0 Hz): LFO speed
- `Depth` (0.0 - 1.0): Modulation depth
- `Feedback` (0.0 - 0.95): Feedback amount
- `Mix` (0.0 - 1.0): Dry/wet balance
- `Stages` (2 - 8): Number of all-pass stages

**Default Settings:** Rate=0.5Hz, Depth=0.7, Feedback=0.5, Mix=0.5, Stages=4  
Creates classic 4-stage phaser sweep with moderate speed and depth, reminiscent of 70s funk and rock tones.

---

### Reverb
High-quality algorithmic reverb based on the Freeverb algorithm with multiple comb and all-pass filters.

**Parameters:**
- `RoomSize` (0.0 - 1.0): Virtual room size
- `Damping` (0.0 - 1.0): High-frequency absorption
- `WetLevel` (0.0 - 1.0): Reverb signal level
- `DryLevel` (0.0 - 1.0): Direct signal level
- `Width` (0.0 - 1.0): Stereo width

**Default Settings:** Size=0.5, Damping=0.5, Wet=0.33, Dry=0.7, Width=1.0  
Produces natural-sounding medium room reverb with balanced wet/dry mix and full stereo width.

---

### Rotary
Leslie speaker cabinet simulation with separate horn and rotor modulation.

**Parameters:**
- `HornSpeed` (2.0 - 15.0 Hz): Horn rotation speed
- `RotorSpeed` (0.5 - 5.0 Hz): Rotor rotation speed
- `Intensity` (0.0 - 1.0): Effect intensity
- `Mix` (0.0 - 1.0): Dry/wet balance
- `IsFast` (boolean): Fast/slow speed switch

**Default Settings:** Horn=6Hz, Rotor=1Hz, Intensity=0.7, Mix=1.0, Fast=false  
Simulates classic Leslie cabinet with moderate rotation speeds, creating the characteristic Doppler and amplitude modulation effects.

## Usage Example

```csharp
// Create and configure effects
var reverb = new Reverb(roomSize: 0.7f, damping: 0.3f);
var delay = new Delay(time: 250, repeat: 0.4f, mix: 0.3f, sampleRate: 44100);

// Process audio samples
Span<float> audioBuffer = GetAudioSamples();
reverb.Process(audioBuffer);
delay.Process(audioBuffer);

// Reset effect state when needed
reverb.Reset();
delay.Reset();
```

All effects inherit from `SampleProcessorBase` and implement the `Process(Span<float> samples)` method for real-time audio processing.