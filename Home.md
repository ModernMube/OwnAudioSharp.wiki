<div align="center">
  <img src="https://github.com/ModernMube/OwnAudioSharp/blob/master/Ownaudiologo.png" alt="Logo" width="400"/>
</div>

<html><body>
<!--StartFragment--><html><head></head><body><h1>OwnAudio Library - Documentation</h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="#overview">Overview</a></li>
<li><a href="#installation--setup">Installation &amp; Setup</a></li>
<li><a href="#quick-start">Quick Start</a></li>
<li><a href="#core-classes">Core Classes</a></li>
<li><a href="#audio-effects">Audio Effects</a></li>
<li><a href="#advanced-usage">Advanced Usage</a></li>
<li><a href="#platform-support">Platform Support</a></li>
<li><a href="#api-reference">API Reference</a></li>
</ol>
<h2>Overview</h2>
<p>OwnAudio is a cross-platform audio library for .NET that provides comprehensive audio playback, recording, and processing capabilities. Built on FFmpeg and PortAudio, it offers a unified interface for audio operations across Windows, macOS, and Linux.</p>
<p><strong>Key Features:</strong></p>
<ul>
<li>Multi-source audio mixing and playback</li>
<li>Real-time audio input/output</li>
<li>Built-in audio effects library</li>
<li>Cross-platform compatibility</li>
<li>High-quality audio processing</li>
</ul>
<h2>Installation &amp; Setup</h2>
<h3>Dependencies</h3>
<p>By default, OwnAudio includes <strong>Miniaudio</strong> which works out of the box. For extended functionality, you can optionally configure <strong>FFmpeg 6</strong> and <strong>Portaudio 2</strong>.</p>
<h4>Windows</h4>
<pre><code class="language-csharp">// Extract FFmpeg 6 and Portaudio 2 DLL to a folder, then:
OwnAudio.Initialize(@"C:\path\to\libraries\");
</code></pre>
<h4>Linux</h4>
<pre><code class="language-bash">sudo apt update
sudo apt install portaudio19-dev ffmpeg
</code></pre>
<pre><code class="language-csharp">// Auto-detection - no path needed
OwnAudio.Initialize();
</code></pre>
<h4>macOS</h4>
<pre><code class="language-bash">brew install portaudio
brew install ffmpeg@6
</code></pre>
<pre><code class="language-csharp">// Auto-detection - no path needed
OwnAudio.Initialize();
</code></pre>
<h3>Basic Initialization</h3>
<pre><code class="language-csharp">// Simple initialization with default settings
bool success = OwnAudio.Initialize();

// With specific host API
bool success = OwnAudio.Initialize(OwnAudioEngine.EngineHostType.WASAPI);

// With custom library path
bool success = OwnAudio.Initialize(@"C:\libraries\", OwnAudioEngine.EngineHostType.ASIO);
</code></pre>
<h2>Quick Start</h2>
<h3>Simple Playback</h3>
<pre><code class="language-csharp">// Initialize library
if (!OwnAudio.Initialize()) return;

// Get SourceManager instance
var sourceManager = SourceManager.Instance;

// Configure output
SourceManager.OutputEngineOptions = new AudioEngineOutputOptions(
    device: OwnAudio.DefaultOutputDevice,
    channels: OwnAudioEngine.EngineChannels.Stereo,
    sampleRate: 44100,
    latency: OwnAudio.DefaultOutputDevice.DefaultHighOutputLatency
);

// Add and play audio file
await sourceManager.AddOutputSource("audio.mp3");
sourceManager.Play();

// Cleanup
sourceManager.Reset();
OwnAudio.Free();
</code></pre>
<h3>Multi-Source Mixing</h3>
<pre><code class="language-csharp">var sourceManager = SourceManager.Instance;

// Add multiple sources
await sourceManager.AddOutputSource("music.mp3");
await sourceManager.AddOutputSource("vocals.wav");

// Control individual volumes
sourceManager.SetVolume(0, 0.8f);  // Music at 80%
sourceManager.SetVolume(1, 1.0f);  // Vocals at 100%

sourceManager.Play();
</code></pre>
<h2>Core Classes</h2>
<h3>OwnAudio (Static)</h3>
<p>Main initialization and device management class.</p>
<p><strong>Properties:</strong></p>
<ul>
<li><code>IsFFmpegInitialized</code>: FFmpeg initialization status</li>
<li><code>IsPortAudioInitialized</code>: PortAudio initialization status</li>
<li><code>DefaultOutputDevice</code>: System default output device</li>
<li><code>DefaultInputDevice</code>: System default input device</li>
<li><code>OutputDevices</code>: Available output devices</li>
<li><code>InputDevices</code>: Available input devices</li>
</ul>
<p><strong>Methods:</strong></p>
<ul>
<li><code>Initialize()</code>: Initialize with defaults</li>
<li><code>Initialize(hostType)</code>: Initialize with specific host API</li>
<li><code>Initialize(libraryPath, hostType)</code>: Initialize with custom paths</li>
<li><code>Free()</code>: Release resources</li>
</ul>
<h3>SourceManager (Singleton)</h3>
<p>Central audio management system for mixing multiple sources.</p>
<p><strong>Key Properties:</strong></p>
<ul>
<li><code>Instance</code>: Singleton access</li>
<li><code>Sources</code>: List of output sources</li>
<li><code>State</code>: Current playback state</li>
<li><code>Volume</code>: Master volume</li>
<li><code>Position</code>: Current playback position</li>
<li><code>Duration</code>: Total duration</li>
<li><code>OutputLevels</code>: Real-time output levels</li>
<li><code>InputLevels</code>: Real-time input levels</li>
</ul>
<p><strong>Essential Methods:</strong></p>
<ul>
<li><code>AddOutputSource(url)</code>: Add audio file source</li>
<li><code>AddRealTimeSource(volume, channels)</code>: Add real-time source</li>
<li><code>AddInputSource(volume)</code>: Add input recording source</li>
<li><code>Play()</code>: Start playback</li>
<li><code>Pause()</code>: Pause playback</li>
<li><code>Stop()</code>: Stop playback</li>
<li><code>Seek(position)</code>: Seek to position</li>
<li><code>Reset()</code>: Clear all sources</li>
</ul>
<h3>Source</h3>
<p>Individual audio file player with advanced controls.</p>
<p><strong>Properties:</strong></p>
<ul>
<li><code>Duration</code>: Audio file duration</li>
<li><code>Position</code>: Current position</li>
<li><code>State</code>: Playback state</li>
<li><code>Volume</code>: Source volume (0.0-1.0)</li>
<li><code>Pitch</code>: Pitch adjustment in semitones (-6.0 to +6.0)</li>
<li><code>Tempo</code>: Tempo adjustment as percentage (-20.0 to +20.0)</li>
<li><code>CustomSampleProcessor</code>: Custom audio processor</li>
</ul>
<p><strong>Methods:</strong></p>
<ul>
<li><code>LoadAsync(url)</code>: Load from file/URL</li>
<li><code>LoadAsync(stream)</code>: Load from stream</li>
<li><code>ChangeState(state)</code>: Change playback state</li>
<li><code>Seek(position)</code>: Seek to position</li>
</ul>
<h3>SourceSound</h3>
<p>Real-time audio streaming source for live audio data.</p>
<p><strong>Usage:</strong></p>
<pre><code class="language-csharp">// Create real-time source
SourceSound source = sourceManager.AddRealTimeSource(0.4f, 1); // 40% volume, mono

// Submit audio samples
float[] samples = GetAudioSamples();
source.SubmitSamples(samples);
</code></pre>
<h2>Audio Effects</h2>
<p>OwnAudio includes a comprehensive effects library. All effects inherit from <code>SampleProcessorBase</code>.</p>
<h3>Available Effects</h3>

Effect | Description | Key Parameters
-- | -- | --
Compressor | Dynamic range control | Threshold, Ratio, Attack, Release
Reverb | Spatial reverb effect | Room Size, Damping, Wet/Dry
Delay | Echo effect | Time, Repeat, Mix
Distortion | Overdrive/distortion | Drive, Mix, Output Gain
Chorus | Modulated delay chorus | Rate, Depth, Voices
Flanger | Jet-like sweeping effect | Rate, Depth, Feedback
Phaser | Phase shift sweeping | Rate, Depth, Stages
Equalizer | 10-band parametric EQ | Frequency, Q, Gain
Enhancer | Harmonic exciter | Mix, Cut Frequency, Gain
Overdrive | Tube-style saturation | Gain, Tone, Mix
Rotary | Leslie speaker simulation | Horn/Rotor Speed, Intensity
DynamicAmp | Adaptive level control | Target Level, Attack, Release


<h3>Configuration Examples</h3>
<pre><code class="language-csharp">// Windows - Professional audio
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.ASIO);

// macOS - Default
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.CoreAudio);

// Linux - Low latency
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.JACK);

// Auto-detect best available
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.None);
</code></pre>
<h2>API Reference</h2>
<h3>Enums</h3>
<h4>SourceState</h4>
<ul>
<li><code>Idle</code>: Not playing</li>
<li><code>Playing</code>: Currently playing</li>
<li><code>Paused</code>: Playback paused</li>
<li><code>Buffering</code>: Loading audio data</li>
<li><code>Recording</code>: Recording audio</li>
</ul>
<h4>EngineHostType</h4>
<ul>
<li><code>None</code>: Auto-detect</li>
<li><code>ASIO</code>: Windows professional audio</li>
<li><code>WASAPI</code>: Windows Audio Session API</li>
<li><code>WDMKS</code>: Windows Driver Model</li>
<li><code>CoreAudio</code>: macOS audio</li>
<li><code>ALSA</code>: Linux audio</li>
<li><code>JACK</code>: Professional cross-platform</li>
</ul>
<h4>EngineChannels</h4>
<ul>
<li><code>Mono</code>: Single channel</li>
<li><code>Stereo</code>: Two channels</li>
</ul>
<h3>Configuration Classes</h3>
<h4>AudioEngineOutputOptions</h4>
<pre><code class="language-csharp">new AudioEngineOutputOptions(
    device: AudioDevice,
    channels: EngineChannels,
    sampleRate: int,
    latency: double
);
</code></pre>
<h4>AudioEngineInputOptions</h4>
<pre><code class="language-csharp">new AudioEngineInputOptions(
    device: AudioDevice,
    channels: EngineChannels,
    sampleRate: int,
    latency: double
);
</code></pre>
<h3>Error Handling</h3>
<p>Most operations throw <code>OwnaudioException</code> on failure. Always wrap in try-catch blocks:</p>
<pre><code class="language-csharp">try
{
    await sourceManager.AddOutputSource("file.mp3");
    sourceManager.Play();
}
catch (OwnaudioException ex)
{
    Console.WriteLine($"Audio error: {ex.Message}");
}
</code></pre>
<h3>Best Practices</h3>
<ol>
<li><strong>Always initialize</strong>: Call <code>OwnAudio.Initialize()</code> before any operations</li>
<li><strong>Resource cleanup</strong>: Call <code>Reset()</code> between sessions and <code>Free()</code> when done</li>
<li><strong>Thread safety</strong>: Modify playback state from main thread</li>
<li><strong>Error handling</strong>: Wrap operations in try-catch blocks</li>
<li><strong>Memory management</strong>: Dispose sources when no longer needed</li>
<li><strong>Buffer sizing</strong>: Lower <code>EngineFramesPerBuffer</code> reduces latency but may cause glitches</li>
</ol>
<h3>Performance Tips</h3>
<ul>
<li>Use <code>EngineFramesPerBuffer = 512</code> for balanced latency/stability</li>
<li>Lower buffer sizes (256) for real-time applications</li>
<li>Higher buffer sizes (1024+) for file processing</li>
<li>Monitor <code>OutputLevels</code>/<code>InputLevels</code> for UI feedback</li>
<li>Reset SourceManager between different audio sessions</li>
</ul></body></html><!--EndFragment-->
</body>
</html># OwnAudio Library - Unified Documentation