<html><body>
<!--StartFragment--><html><head></head><body><h1>OwnAudio Library Documentation</h1>
<p>A cross-platform audio library for .NET that provides audio playback and recording capabilities using FFmpeg and PortAudio.</p>
<h2>Overview</h2>
<p>OwnAudio is a .NET library that leverages FFmpeg for audio file processing and PortAudio for audio I/O across multiple platforms (Windows, macOS, and Linux). It provides a unified interface for audio operations regardless of the underlying operating system.</p>
<h2>Installation</h2>
<p>The library requires FFmpeg and PortAudio native libraries to be available on your system. These can be placed in specific system directories or provided via custom paths during initialization.</p>
<h2>Initialization</h2>
<p>Before using OwnAudio functionality, you must initialize the library. There are several ways to initialize:</p>
<pre><code class="language-csharp">// Method 1: Default initialization using system libraries
bool success = OwnAudio.Initialize();

// Method 2: Initialize with a specific host API
bool success = OwnAudio.Initialize(OwnAudioEngine.EngineHostType.WASAPI);

// Method 3: Initialize with a custom FFmpeg path
bool success = OwnAudio.Initialize("/path/to/ffmpeg");

// Method 4: Initialize with both custom FFmpeg path and host API
bool success = OwnAudio.Initialize("/path/to/ffmpeg", OwnAudioEngine.EngineHostType.ASIO);
</code></pre>
<h2>Public Properties</h2>
<h3>State Properties</h3>

Property | Type | Description
-- | -- | --
IsFFmpegInitialized | bool | Indicates whether FFmpeg has been successfully initialized
IsPortAudioInitialized | bool | Indicates whether PortAudio has been successfully initialized
FFmpegPath | string? | The path to FFmpeg native libraries
PortAudioPath | string? | The path to the PortAudio native library
HostID | int | The API ID of the selected audio system


<h2>Host API Types</h2>
<p>The <code>OwnAudioEngine.EngineHostType</code> enum allows you to specify which audio system to use:</p>
<ul>
<li><code>None</code>: Uses the default for the current platform</li>
<li><code>ASIO</code>: For professional audio on Windows</li>
<li><code>WASAPI</code>: Windows Audio Session API</li>
<li><code>WDMKS</code>: Windows Driver Model Kernel Streaming</li>
<li><code>CoreAudio</code>: For macOS audio</li>
<li><code>ALSA</code>: Advanced Linux Sound Architecture</li>
<li><code>JACK</code>: Professional audio for Linux/macOS</li>
</ul>
<h2>Platform Support</h2>
<p>OwnAudio automatically detects and configures itself for different platforms:</p>
<ul>
<li><strong>Windows</strong>: Uses WASAPI by default</li>
<li><strong>macOS</strong>: Uses CoreAudio by default</li>
<li><strong>Linux</strong>: Uses ALSA by default</li>
</ul>
<h2>Error Handling</h2>
<p>Most methods throw <code>OwnaudioException</code> if operations fail. Ensure you properly handle these exceptions in your code.</p>
<h2>Usage Example</h2>
<pre><code class="language-csharp">// Initialize the library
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
</code></pre>
<h2>Notes</h2>
<ul>
<li>The library must be properly initialized before any audio operations.</li>
<li>Always call <code>Free()</code> when you're done using the library to release resources.</li>
<li>Some operations require both FFmpeg and PortAudio to be successfully initialized.</li>
<li>If no suitable output devices are available, initialization will fail.</li>
</ul>
<h2>Internal Constants</h2>
<p>The library uses the following audio format constants internally:</p>
<ul>
<li>FFmpeg Sample Format: <code>AV_SAMPLE_FMT_FLT</code></li>
<li>PortAudio Sample Format: <code>paFloat32</code></li>
</ul></body></html><!--EndFragment-->
</body>
</html>