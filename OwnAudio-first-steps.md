# OwnAudio API - Developer Documentation

## Introduction

The OwnAudio API provides an easy-to-use interface for handling and playing audio files across different platforms. The API communicates with native audio systems in the background and offers a high-level abstraction for developers.

## System Requirements

The OwnAudio API requires the following external dependencies:
- **PortAudio** (version 19)
- **FFmpeg library** (version 7)

## Installation and Setup

1. **Accessing Dependencies**:
   - After compilation, the necessary dependencies for your system can be found in a compressed file within the `LIB` directory of the executable's folder.
   - **Important**: Before use, the required files must be extracted to the `LIB` directory.
   - If the program cannot find the necessary dependencies in the system, it will look for them in this `LIB` folder. If they are not extracted and cannot be found there either, the program will display an error message.

## Using the API

### 1. Initializing OwnAudio

There are several options for initialization:

```csharp
// With default settings
OwnAudio.Initialize();

// Using a specified native API
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.ASIO);

// Using a custom directory for external dependencies and selecting a specific API
OwnAudio.Initialize(@"C:\ffmpeg\", OwnAudioEngine.EngineHostType.ASIO);
```

**Tip**: If you don't know which audio API can be used on the current system, use the following setting:

```csharp
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.None);
```

In this case, the system's default API will be used.

### 2. Querying Input and Output Devices

To get a list of available devices:

```csharp
// Query output devices
IReadOnlyCollection<AudioDevice> outDevices = OwnAudio.OutputDevices;
foreach(AudioDevice outItem in outDevices)
{
    Console.WriteLine(outItem.Name);  
}

// Query input devices
IReadOnlyCollection<AudioDevice> inDevices = OwnAudio.InputDevices;
foreach(AudioDevice inItem in inDevices)
{
    Console.WriteLine(inItem.Name);  
}
```

### 3. Configuring Input and Output Settings

You can create custom configurations or use default settings:

```csharp
// Output settings
AudioEngineOutputOptions audioEngineOptions = new AudioEngineOutputOptions(
    device: OwnAudio.DefaultOutputDevice,
    channels: OwnAudioEngine.EngineChannels.Stereo,
    sampleRate: OwnAudio.DefaultOutputDevice.DefaultSampleRate,
    latency: OwnAudio.DefaultOutputDevice.DefaultHighOutputLatency
);

// Input settings
AudioEngineInputOptions audioInputOptions = new AudioEngineInputOptions(
    device: OwnAudio.DefaultInputDevice,
    channels: OwnAudioEngine.EngineChannels.Mono,
    sampleRate: OwnAudio.DefaultInputDevice.DefaultSampleRate,
    latency: OwnAudio.DefaultInputDevice.DefaultLowInputLatency
);
```

### 4. Configuring the SourceManager

The SourceManager is the central component of the OwnAudio API that handles audio playback and processing:

```csharp
// Setting up SourceManager
SourceManager.OutputEngineOptions = audioEngineOptions;
SourceManager.InputEngineOptions = audioInputOptions;
SourceManager.EngineFramesPerBuffer = 512;

// Getting a SourceManager instance
var sourceManager = SourceManager.Instance;

// Adding event handlers
sourceManager.StateChanged += OnStateChanged;
sourceManager.PositionChanged += OnPositionChanged;

// Adding and playing an audio file
sourceManager.AddOutputSource(AudioFile);
sourceManager.Play();
```

## Event Handling

The OwnAudio API provides several events to track playback status:

- **StateChanged**: Activates when the playback state changes (e.g., playing, paused, stopped).
- **PositionChanged**: Activates when the playback position changes.

## Summary

The OwnAudio API offers a powerful and flexible solution for handling and playing audio files across different platforms. The API is easy to use and allows developers to configure the audio system in detail.

Happy coding!
