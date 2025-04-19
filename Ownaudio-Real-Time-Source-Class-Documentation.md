# SourceSound

`SourceSound` is a real-time audio source component that allows external sample data to be pushed into the audio engine for processing and playback. It works together with the `SourceManager` to enable multi-source audio mixing and processing.

## Overview

The `SourceSound` class provides functionality for real-time audio streaming, allowing applications to submit audio samples for immediate processing and playback. It supports various channel configurations and includes features for volume control, state management, and custom sample processing.

## Integration with SourceManager

`SourceSound` is designed to work with the `SourceManager` singleton, which:

- Manages multiple audio sources (both file-based and real-time)
- Handles audio mixing and processing
- Controls playback state across all sources
- Provides unified volume, pitch, and tempo controls
- Manages audio engine initialization and termination

## Usage with SourceManager

```csharp
// Get the singleton instance of SourceManager
var manager = SourceManager.Instance;

// Create a mono input real-time source
var source = new SourceSound(inputDataChannels: 1);

// Add custom processing if needed
source.CustomSampleProcessor = new MyCustomProcessor();

// Set volume for the source
source.Volume = 0.8f;

// Add the source to the manager's Sources collection
manager.Sources.Add(source);

// Start playback through the manager
manager.Play();

// Submit audio samples to the real-time source
float[] samples = GetAudioSamples(); // Your method to obtain audio samples
source.SubmitSamples(samples);

// Stop playback when done
manager.Stop();

// Reset the manager to clear all sources
manager.Reset();
```

## Constructor

```csharp
public SourceSound(int inputDataChannels = 1)
```

- `inputDataChannels`: Number of audio channels in the input data (default: 1 for mono)

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Duration` | `TimeSpan` | Gets the total duration of the audio source (always `TimeSpan.Zero` for real-time sources) |
| `Position` | `TimeSpan` | Gets the current playback position of the audio source |
| `State` | `SourceState` | Gets the current state of the audio source (Idle, Playing, Paused, Buffering) |
| `IsSeeking` | `bool` | Gets or sets a value indicating whether a seek operation is in progress (seeking is a no-op for real-time streams) |
| `Volume` | `float` | Gets or sets the playback volume multiplier (range: 0.0 to 1.0) |
| `Pitch` | `double` | Gets or sets the playback pitch adjustment (0 means no change) |
| `Tempo` | `double` | Gets or sets the playback tempo adjustment (0 means no change) |
| `CustomSampleProcessor` | `SampleProcessorBase?` | Gets or sets a custom sample processor that can modify audio samples in real time |
| `Logger` | `ILogger?` | Gets or sets an optional logger for diagnostic output |
| `SourceSampleData` | `ConcurrentQueue<float[]>` | Gets the queue that holds submitted audio sample arrays for processing |
| `InputDataChannels` | `int` | Gets the number of channels in the incoming audio (1 = mono, 2 = stereo) |

## Events

| Event | Type | Description |
|-------|------|-------------|
| `StateChanged` | `EventHandler?` | Occurs when the playback state of the source changes |
| `PositionChanged` | `EventHandler?` | Occurs when the playback position of the source changes |

## Methods

### SubmitSamples

```csharp
public void SubmitSamples(float[] samples)
```

Submits an array of audio samples for real-time processing and playback. The method handles channel conversion between the input format and the engine's output format.

- `samples`: The array of floating-point audio samples to process and enqueue

### ChangeState

```csharp
public void ChangeState(SourceState state)
```

Changes the playback state of the source. This method is called automatically by `SourceManager` when playback state changes.

- `state`: The desired state (Idle, Playing, or Paused)

### Seek

```csharp
public void Seek(TimeSpan position)
```

Seeks to the specified position in the audio source. Note that this is a no-op for real-time streams.

- `position`: The target playback position

### Dispose

```csharp
public void Dispose()
```

Disposes the source, stops playback, clears queued samples, and suppresses finalization.

## Sample Processing Flow

When using `SourceSound` with `SourceManager`:

1. Application calls `SubmitSamples()` on the `SourceSound` instance
2. `SourceSound` processes the samples through its internal custom processor and volume processor
3. Processed samples are added to the `SourceSampleData` queue
4. `SourceManager`'s mixing engine thread dequeues samples from all active sources
5. `SourceManager` mixes the samples together and applies its own processing
6. Mixed samples are sent to the audio output device

## Channel Conversion

The class handles the following channel conversion scenarios:

- Mono input to stereo output: The mono sample is duplicated to both left and right channels
- Stereo input to mono output: Left and right channels are averaged
- Same format: Direct channel mapping

## SourceManager Configuration

For best results with `SourceSound`, ensure the `SourceManager` is properly configured:

```csharp
// Configure output options
SourceManager.OutputEngineOptions = new AudioEngineOutputOptions
{
    Channels = OwnAudioEngine.EngineChannels.Stereo,
    SampleRate = 44100
};

// Set engine buffer size (affects latency)
SourceManager.EngineFramesPerBuffer = 1024; // Lower values reduce latency but may cause glitches
```
