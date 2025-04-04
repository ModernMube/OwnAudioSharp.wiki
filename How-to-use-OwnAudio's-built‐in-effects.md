# OwnAudio FX - Effect Processing Guide

This guide explains how to use built-in and external effects with the OwnAudio API after initialization ([see the main API documentation for initialization details](https://github.com/ModernMube/OwnAudioSharp/wiki/OwnAudio-first-steps)).

## Basic Effect Usage

### Example: Using the Built-in Compressor

There are two approaches to applying effects to your audio stream:

#### 1. Direct Assignment to SourceManager

```csharp
_sourceManager.CustomSampleProcessor = new Ownaudio.Fx.Compressor(
    threshold: 0.5f,    // -6 dB
    ratio: 4.0f,        // 4:1 compression ratio
    attackTime: 100f,   // 100 ms
    releaseTime: 200f,  // 200 ms
    makeupGain: 1.0f,   // 0 dB
    sampleRate: SourceManager.OutputEngineOptions.SampleRate
);
```

This method is useful when you need a constant effect and don't need to modify its parameters during operation.

#### 2. Variable Reference (Recommended Approach)

```csharp
Ownaudio.Fx.Compressor _compressor = new Ownaudio.Fx.Compressor(
    threshold: 0.5f,    // -6 dB
    ratio: 4.0f,        // 4:1 compression ratio
    attackTime: 100f,   // 100 ms
    releaseTime: 200f,  // 200 ms
    makeupGain: 1.0f,   // 0 dB
    sampleRate: SourceManager.OutputEngineOptions.SampleRate
);

player.CustomSampleProcessor = _compressor;
```

With this approach, you can modify parameters later and toggle the effect on/off:

```csharp
// Adjust parameters at runtime
_compressor.MakeupGain = 0.8f;

// Disable the effect
_compressor.IsEnabled = false;
```

## Multi-Effect Processing

For more complex audio processing, you can create an effect container that applies multiple effects in sequence.

### Creating an Effect Container

```csharp
public class FXContainer : SampleProcessorBase
{
    Compressor _compressor = new Compressor(
        threshold: 0.5f,    // -6 dB
        ratio: 4.0f,        // 4:1 compression ratio
        attackTime: 100f,   // 100 ms
        releaseTime: 200f,  // 200 ms
        makeupGain: 1.0f,   // 0 dB
        sampleRate: SourceManager.OutputEngineOptions.SampleRate
    );

    Enhancer _enhancer = new Enhancer(
        mix: 0.2f,          // 20% of the original signal is mixed back
        cutFreq: 4000.0f,   // High-pass cutoff 4000 Hz
        gain: 2.5f,         // Pre-saturation amplification 2.5x
        sampleRate: SourceManager.OutputEngineOptions.SampleRate
    );

    DynamicAmp _dynamicAmp = new DynamicAmp(
        targetLevel: 0.45f,         // Lower target level for better dynamics
        attackTimeSeconds: 1.25f,   // Slower attack for more natural rise
        releaseTimeSeconds: 2.25f,  // Longer release for unnoticeable decay
        noiseThreshold: 0.035f      // Low noise threshold to preserve quiet parts
    );

    public override void Process(Span<float> sample)
    {
        _compressor.Process(sample);
        _enhancer.Process(sample);
        _dynamicAmp.Process(sample);
    }
}
```

### Using the Effect Container

```csharp
_sourceManager.CustomSampleProcessor = new FXContainer();
```

For better control, it's recommended to instantiate the container as a variable:

```csharp
FXContainer _fxContainer = new FXContainer();
_sourceManager.CustomSampleProcessor = _fxContainer;
```

This allows you to:
- Access and modify individual effect parameters
- Enable/disable specific effects
- Change the processing order by modifying the `Process` method implementation

## Effect Signal Path

The order of effects in the `Process` method determines the signal path of your audio processing chain. You can modify this order to achieve different sonic results:

```csharp
public override void Process(Span<float> sample)
{
    // Different order example
    _enhancer.Process(sample);      // First apply enhancement
    _compressor.Process(sample);    // Then compress the enhanced signal
    _dynamicAmp.Process(sample);    // Finally apply dynamic amplification
}
```

Happy effect processing!