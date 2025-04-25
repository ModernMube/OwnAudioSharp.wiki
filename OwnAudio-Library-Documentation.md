# OwnAudio Library Documentation

A cross-platform audio library for .NET that provides audio playback and recording capabilities using FFmpeg and PortAudio.

## Overview

OwnAudio is a .NET library that leverages FFmpeg for audio file processing and PortAudio for audio I/O across multiple platforms (Windows, macOS, and Linux). It provides a unified interface for audio operations regardless of the underlying operating system.

## Installation

The library requires FFmpeg and PortAudio native libraries to be available on your system. These can be placed in specific system directories or provided via custom paths during initialization.

## Initialization

Before using OwnAudio functionality, you must initialize the library. There are several ways to initialize:

```csharp
// Method 1: Default initialization using system libraries
bool success = OwnAudio.Initialize();

// Method 2: Initialize with a specific host API
bool success = OwnAudio.Initialize(OwnAudioEngine.EngineHostType.WASAPI);

// Method 3: Initialize with a custom FFmpeg and Portaudio path
bool success = OwnAudio.Initialize("/path/to/librarypath");

// Method 4: Initialize with both custom FFmpeg and Portaudio path and host API
bool success = OwnAudio.Initialize("/path/to/librarypath", OwnAudioEngine.EngineHostType.ASIO);
```

## Public Properties

### State Properties

| Property | Type | Description |
|----------|------|-------------|
| `IsFFmpegInitialized` | `bool` | Indicates whether FFmpeg has been successfully initialized |
| `IsPortAudioInitialized` | `bool` | Indicates whether PortAudio has been successfully initialized |
| `LibraryPath` | `string?` | The path to FFmpeg and Portaudio native libraries |
| `PortAudioPath` | `string?` | The path to the PortAudio native library |
| `HostID` | `int` | The API ID of the selected audio system |

### Audio Device Properties

| Property | Type | Description |
|----------|------|-------------|
| `DefaultOutputDevice` | `AudioDevice` | The default audio output device on the current system |
| `DefaultInputDevice` | `AudioDevice` | The default audio input device on the current system |
| `OutputDevices` | `IReadOnlyCollection<AudioDevice>` | List of all available audio output devices |
| `InputDevices` | `IReadOnlyCollection<AudioDevice>` | List of all available audio input devices |

## Public Methods

| Method | Description |
|--------|-------------|
| `Initialize()` | Initializes OwnAudio with system default settings |
| `Initialize(OwnAudioEngine.EngineHostType hostType)` | Initializes OwnAudio with a specific host API type |
| `Initialize(string? libraryPath, OwnAudioEngine.EngineHostType hostType = OwnAudioEngine.EngineHostType.None)` | Initializes OwnAudio with a custom FFmpeg and Portaudio path and optional host type |
| `Free()` | Terminates processes and frees memory used by PortAudio |

## Host API Types

The `OwnAudioEngine.EngineHostType` enum allows you to specify which audio system to use:

- `None`: Uses the default for the current platform
- `ASIO`: For professional audio on Windows
- `WASAPI`: Windows Audio Session API
- `WDMKS`: Windows Driver Model Kernel Streaming
- `CoreAudio`: For macOS audio
- `ALSA`: Advanced Linux Sound Architecture
- `JACK`: Professional audio for Linux/macOS

## Platform Support

OwnAudio automatically detects and configures itself for different platforms:

- **Windows**: Uses WASAPI by default
- **macOS**: Uses CoreAudio by default 
- **Linux**: Uses ALSA by default

## Error Handling

Most methods throw `OwnaudioException` if operations fail. Ensure you properly handle these exceptions in your code.

## Usage Example

```csharp
// Initialize the library
if (!OwnAudio.Initialize())
{
    Console.WriteLine("Failed to initialize OwnAudio!");
    return;
}

try
{
    // Display available output devices
    Console.WriteLine("Available output devices:");
    foreach (var device in OwnAudio.OutputDevices)
    {
        Console.WriteLine($"- {device.Name}");
    }

    // Get default output device
    var defaultDevice = OwnAudio.DefaultOutputDevice;
    Console.WriteLine($"Default output device: {defaultDevice.Name}");

    // Your audio processing code here...
}
finally
{
    // Free resources when done
    OwnAudio.Free();
}
```

## Notes

- The library must be properly initialized before any audio operations.
- Always call `Free()` when you're done using the library to release resources.
- Some operations require both FFmpeg and PortAudio to be successfully initialized.
- If no suitable output devices are available, initialization will fail.

## Internal Constants

The library uses the following audio format constants internally:

- FFmpeg Sample Format: `AV_SAMPLE_FMT_FLT`
- PortAudio Sample Format: `paFloat32`
