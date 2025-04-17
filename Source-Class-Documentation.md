# Ownaudio Source Class Documentation

## Overview

The `Source` class is a key component of the Ownaudio library, providing functionality for loading and controlling audio playback. It implements the `ISource` interface and offers essential features for audio processing, including volume control, pitch shifting, and tempo adjustment.

## Main Features

- Loading audio from files and streams
- Play, pause, stop, and seek controls
- Volume, pitch, and tempo adjustment
- Audio sample processing
- Frame-based audio decoding and playback

## Public Interface

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Duration` | `TimeSpan` | Gets the total duration of the loaded audio file. |
| `Position` | `TimeSpan` | Gets the current playback position. |
| `State` | `SourceState` | Gets the current playback state (Idle, Playing, Paused, Buffering). |
| `IsSeeking` | `bool` | Gets or sets whether the player is currently seeking an audio stream. |
| `Volume` | `float` | Gets or sets the audio volume (0.0 to 1.0). |
| `Pitch` | `double` | Gets or sets the pitch of the source in semitones (-6.0 to +6.0). |
| `Tempo` | `double` | Gets or sets the tempo of the source as a percentage (-20.0 to +20.0). |
| `CustomSampleProcessor` | `SampleProcessorBase` | Gets or sets a custom sample processor for audio manipulation. |
| `Logger` | `ILogger` | Gets or sets the logger instance for diagnostic information. |
| `SourceSampleData` | `ConcurrentQueue<float[]>` | Gets the queue that holds processed audio sample data. |
| `IsLoaded` | `bool` | Gets whether an audio source is loaded and ready for playback. |

### Events

| Event | Type | Description |
|-------|------|-------------|
| `StateChanged` | `EventHandler` | Raised when the player state changes (e.g., from Playing to Paused). |
| `PositionChanged` | `EventHandler` | Raised when the player position changes during playback. |

### Methods

#### Loading Audio

```csharp
Task<bool> LoadAsync(string url)
```
Loads audio from a file path or URL.

```csharp
Task<bool> LoadAsync(Stream stream)
```
Loads audio from a stream.

#### Playback Control

```csharp
void ChangeState(SourceState state)
```
Changes the playback state (Idle, Playing, Paused, Buffering).

```csharp
void Seek(TimeSpan position)
```
Seeks to the specified position in the audio.

#### Audio Data Access

```csharp
byte[] GetByteAudioData(TimeSpan position)
```
Returns the contents of the audio file loaded into the source as a byte array.

```csharp
float[] GetFloatAudioData(TimeSpan position)
```
Returns the contents of the audio file loaded into the source as a float array.

#### Resource Management

```csharp
void Dispose()
```
Releases resources used by the Source.

## Usage Examples

### Basic Playback

```csharp
// Create a new source
using var source = new Source();

// Load audio file and play
await source.LoadAsync("path/to/audiofile.mp3");
source.ChangeState(SourceState.Playing);

// Adjust volume
source.Volume = 0.8f;
```

### Using Pitch and Tempo Adjustments

```csharp
// Create a new source
using var source = new Source();
await source.LoadAsync("path/to/audiofile.mp3");

// Set pitch adjustment (in semitones)
source.Pitch = 2.0; // Raise pitch by 2 semitones

// Set tempo adjustment (as percentage)
source.Tempo = 10.0; // Increase tempo by 10%

// Start playback
source.ChangeState(SourceState.Playing);
```

### Implementing Custom Sample Processing

```csharp
// Create a custom processor (inheriting from SampleProcessorBase)
public class MyProcessor : SampleProcessorBase
{
    public override void Process(Span<float> samples)
    {
        // Process samples here
        // Example: Increase amplitude
        for (int i = 0; i < samples.Length; i++)
        {
            samples[i] *= 1.2f; // Increase by 20%
        }
    }
}

// Apply to source
using var source = new Source();
await source.LoadAsync("path/to/audiofile.mp3");
source.CustomSampleProcessor = new MyProcessor();
source.ChangeState(SourceState.Playing);
```

### Position and State Monitoring

```csharp
// Create a new source
using var source = new Source();

// Subscribe to events
source.PositionChanged += (sender, e) => {
    Console.WriteLine($"Position: {source.Position}");
};

source.StateChanged += (sender, e) => {
    Console.WriteLine($"State: {source.State}");
};

// Load and play
await source.LoadAsync("path/to/audiofile.mp3");
source.ChangeState(SourceState.Playing);
```

## Internal Architecture

The `Source` class uses a multi-threaded architecture for audio playback:

1. **Decoder Thread**: Continuously decodes audio data from the source
2. **Engine Thread**: Processes decoded data and applies effects
3. **SoundTouch Processing**: Handles pitch and tempo adjustments
4. **Sample Processing**: Applies volume and custom sample processing

## Notes on Implementation

- The `Source` class uses the FFmpeg library for decoding various audio formats
- Audio processing is performed on float samples for high-quality results
- The SoundTouch library provides real-time pitch and tempo adjustments
- All processing is done on background threads to avoid UI blocking

## Thread Safety

Most operations are thread-safe, but it's recommended to call control methods (Play, Pause, Stop, Seek) from a single thread.
