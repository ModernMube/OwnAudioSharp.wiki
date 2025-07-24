# Ownaudio SourceManager Class Documentation

## Overview

The `SourceManager` class provides a comprehensive audio management system for mixing and playing multiple audio sources simultaneously, with support for input recording. It follows the Singleton pattern, ensuring only one instance exists throughout the application lifecycle.

## Key Features

- Mix and play multiple audio sources simultaneously
- Record audio input from input devices
- Control playback (play, pause, stop, seek)
- Adjust volume, pitch, and tempo of audio sources
- Monitor audio levels for both input and output
- Save mixed audio to file

## Core Classes and Interfaces

### ISource Interface

The `ISource` interface defines the contract for loading and controlling audio playback.

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Duration` | `TimeSpan` | Gets total duration from loaded audio file |
| `Position` | `TimeSpan` | Gets current player position |
| `State` | `SourceState` | Gets current playback state |
| `IsSeeking` | `bool` | Gets whether or not the player is currently seeking an audio stream |
| `Volume` | `float` | Gets or sets audio volume |
| `Pitch` | `double` | Gets or sets the pitch of the source in semitones |
| `Tempo` | `double` | Gets or sets the tempo of the source as a percentage |
| `CustomSampleProcessor` | `SampleProcessorBase` | Gets or sets custom sample processor |
| `Logger` | `ILogger` | Gets or sets logger instance |
| `SourceSampleData` | `ConcurrentQueue<float[]>` | Gets queue object that holds queued audio frames |

#### Methods

| Method | Parameters | Return Type | Description |
|--------|------------|-------------|-------------|
| `Seek` | `TimeSpan position` | `void` | Seeks loaded audio to the specified position |
| `ChangeState` | `SourceState state` | `void` | Changes the status of the given resource |
| `GetByteAudioData` | `TimeSpan position` | `byte[]` | Returns the contents of the audio file loaded into the source in a byte array |
| `GetFloatAudioData` | `TimeSpan position` | `float[]` | Returns the contents of the audio file loaded into the source in a float array |

### SourceManager Class

The `SourceManager` class is the core component that manages audio mixing and playback.

#### Public Events

| Event | Type | Description |
|-------|------|-------------|
| `StateChanged` | `EventHandler` | Status change event |
| `PositionChanged` | `EventHandler` | The position change event |

#### Public Static Properties

| Property | Type | Description |
|----------|------|-------------|
| `Instance` | `SourceManager` | Public static property to access the single instance |
| `OutputEngineOptions` | `AudioEngineOutputOptions` | Output audio engine parameters |
| `InputEngineOptions` | `AudioEngineInputOptions` | Input audio engine parameters |
| `EngineFramesPerBuffer` | `int` | Audio Engine Frames per Buffer |

#### Public Instance Properties

| Property | Type | Description |
|----------|------|-------------|
| `Sources` | `List<ISource>` | List of added output sources |
| `SourcesInput` | `List<ISource>` | List of added input sources |
| `IsLoaded` | `bool` | The resources have been loaded successfully |
| `IsRecorded` | `bool` | Is there an input source added? |
| `Duration` | `TimeSpan` | Length of playback time of sources |
| `Position` | `TimeSpan` | Current playback position |
| `State` | `SourceState` | The current status of the mix |
| `IsSeeking` | `bool` | This search is in progress in the mix |
| `Volume` | `float` | The playback volume of the mix |
| `Logger` | `ILogger` | The process that performs the logging |
| `CustomSampleProcessor` | `SampleProcessorBase` | A process that modifies data |
| `IsWriteData` | `bool` | Specifies whether to save audio data during playback |
| `OutputLevels` | `(float left, float right)` | Stereo audio output level |
| `InputLevels` | `(float left, float right)` | Stereo audio input level |

#### Public Methods

| Method | Parameters | Return Type | Description |
|--------|------------|-------------|-------------|
| `AddOutputSource` | `string url` | `Task<bool>` | Add an output source |
| `AddEmptyOutputSource` | | `Task<bool>` | Add an empty output source |
| `AddInputSource` | `float inputVolume = 0f` | `Task<bool>` | Add an input source |
| `RemoveOutputSource` | `int SourceID` | `Task<bool>` | Removes the output source |
| `RemoveInputSource` | | `Task<bool>` | Remove input |
| `Play` | `string fileName, short bitPerSamples` | `void` | Play mixed sources and save to file |
| `Play` | | `void` | Play mixed sources |
| `Pause` | | `void` | Pauses playback |
| `Stop` | | `void` | Stops playback |
| `Seek` | `TimeSpan position` | `void` | Find the specified position in the sources |
| `Reset` | | `bool` | Completely resets the player to its initial state |
| `GetUnifiedDecoderOptions` | | `FFmpegDecoderOptions` | Uniform format settings for all sources |
| `SetVolume` | `int index, float volume` | `void` | All source volume |
| `SetPitch` | `int index, double pitch` | `void` | Adjust the pitch of each source |
| `SetTempo` | `int index, double tempo` | `void` | Adjust the tempo of each source |
| `Dispose` | | `void` | Dispose resources |

## Source States (SourceState Enum)

| Value | Description |
|-------|-------------|
| `Idle` | Indicates that the playback state is currently idle |
| `Playing` | Indicates that the playback state is currently playing an audio |
| `Buffering` | Indicates that the playback is currently buffering |
| `Paused` | Indicates that the playback state is currently paused |
| `Recording` | Indicates that you are currently recording audio in the recording state |

## Usage Examples

### Initialize and Play Audio

```csharp
// Get the singleton instance
var sourceManager = SourceManager.Instance;

// Setup logger if needed
sourceManager.Logger = new YourLoggerImplementation();

// Add an output audio source
await sourceManager.AddOutputSource("path/to/audio/file.mp3");

// Play the audio
sourceManager.Play();
```

### Mix Multiple Sources

```csharp
// Add multiple sources
await sourceManager.AddOutputSource("path/to/music.mp3", "Track1");
await sourceManager.AddOutputSource("path/to/vocals.mp3", "Track2");

// Adjust volumes for each source
sourceManager[Track1].Volume(0.8f);  // Music at 80% volume
sourceManager[Track2].Volume(1.0f);  // Vocals at 100% volume

// Play the mixed audio
sourceManager.Play();
```

### Record and Mix Input

```csharp
// Configure input settings
SourceManager.InputEngineOptions.Device = OwnAudio.DefaultInputDevice;
SourceManager.InputEngineOptions.Channels = OwnAudioEngine.EngineChannels.Stereo;

// Add input source with volume
await sourceManager.AddInputSource(0.7f, "InputTrack");  // Input at 70% volume

// Add background music
await sourceManager.AddOutputSource("path/to/backing_track.mp3", "MusicTrack");

// Play and record to file
sourceManager.Play("output_recording.wav", 16);  // 16-bit recording
```

### Tempo and Pitch Adjustments

```csharp
// Add a source
await sourceManager.AddOutputSource("path/to/audio.mp3", "Trackname");

// Adjust pitch (semitones)
sourceManager[Trackname].Pitch(2.0f);  // Raise pitch by 2 semitones

// Adjust tempo (percentage)
sourceManager[Trackname].Tempo(1.2f);  // Increase tempo by 20%

// Play the modified audio
sourceManager.Play();
```

### Clean Up

```csharp
// Reset player state
sourceManager.Reset();

// Dispose resources when done
sourceManager.Dispose();
```

## Important Notes

1. The `SourceManager` follows the Singleton pattern. Always access it via `SourceManager.Instance`.
2. Always check the return values of methods like `AddOutputSource` to ensure operations succeed.
3. For memory management, call `Reset()` between different audio processing sessions and `Dispose()` when completely done.
4. Monitor `OutputLevels` and `InputLevels` to visualize audio levels in UI.
5. Use the `StateChanged` and `PositionChanged` events to update UI elements.

## Thread Safety

The `SourceManager` uses locks for thread-critical operations. Most methods are thread-safe, but for best results:
- Modify playback state (Play, Pause, Stop) from the main UI thread
- Avoid rapid concurrent modifications to the source list
