# OwnAudio API - Developer Documentation

## Introduction

The OwnAudio API provides an easy-to-use interface for handling and playing audio files across different platforms. The API communicates with native audio systems in the background and offers a high-level abstraction for developers.

## Optional dependencies: Portaudio and FFmpeg

By default, our code includes **Miniaudio**, which is ready to use for all systems, so you can get started right away!

If you want to use **Portaudio** and **FFmpeg** on certain platforms for extended functionality, you can configure them as follows:

### Windows

1. Grab the **FFmpeg 6** files and extract them to a folder.

2. Copy the **Portaudio 2** DLL file to the same folder.

3. When you initialize `OwnAudio` in your code, just point to the folder path.

### Linux

1. Use Synaptic package manager (or your distribution's equivalent) to install `portaudio19-dev` (this usually provides Portaudio v2) and `ffmpeg` (version 6 or compatible).
* For example, on Debian/Ubuntu based systems:

```bash
sudo apt update
sudo apt install portaudio19-dev ffmpeg

```
(Note: Package names may vary slightly depending on your Linux distribution. Make sure you get libraries compatible with FFmpeg version 6.)

2. `OwnAudio` is smart and will automatically find and use them if they are installed systemwide.

### macOS

1. Launch the terminal and use Homebrew:

```bash
brew install portaudio
brew install ffmpeg@6

```
2. After installation, the code will automatically detect and prioritize Portaudio and FFmpeg.

### Android and iOS

* Good news! **Miniaudio** works out of the box on Android and iOS. These platforms don't require any additional steps to handle audio.

---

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
