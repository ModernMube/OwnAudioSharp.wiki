# OwnAudio API - Fejlesztői Dokumentáció

## Bevezető

Az OwnAudio API egy könnyen használható interfészt biztosít hangfájlok kezeléséhez és lejátszásához különböző platformokon. Az API a háttérben natív hangrendszerekkel kommunikál, és magas szintű absztrakciót nyújt a fejlesztőknek.

## Rendszerkövetelmények

Az OwnAudio API működéséhez a következő külső függőségek szükségesek:
- **PortAudio** (19-es verzió)
- **FFmpeg library** (7-es verzió)

## Telepítés és Beállítás

1. **Függőségek elérhetősége**:
   - A fordítás után a futtatható fájl mappájában egy `LIB` könyvtárban megtalálhatók az adott rendszerhez szükséges függőségek tömörített formában.
   - **Fontos**: Használat előtt a szükséges fájlokat ki kell csomagolni a `LIB` könyvtárba.
   - Ha a program nem találja a rendszerben a szükséges függőségeket, akkor ebben a `LIB` mappában keresi azokat. Ha itt sem találja, hibaüzenetet fog megjeleníteni.

## Az API használata

### 1. Az OwnAudio inicializálása

Több lehetőség van az inicializálásra:

```csharp
// Alapértelmezett beállításokkal
OwnAudio.Initialize();

// Megadott natív API használata
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.ASIO);

// Saját könyvtár használata a külső függőségekhez és adott API kiválasztása
OwnAudio.Initialize(@"C:\ffmpeg\", OwnAudioEngine.EngineHostType.ASIO);
```

**Tipp**: Ha nem tudjuk, milyen audio API-t lehet az adott rendszeren használni, használjuk a következő beállítást:

```csharp
OwnAudio.Initialize(OwnAudioEngine.EngineHostType.None);
```

Ebben az esetben a rendszer alapértelmezett API-ja lesz használva.

### 2. Bemeneti és kimeneti eszközök lekérdezése

Az elérhető eszközök listájának megszerzése:

```csharp
// Kimeneti eszközök lekérdezése
IReadOnlyCollection<AudioDevice> outDevices = OwnAudio.OutputDevices;
foreach(AudioDevice outItem in outDevices)
{
    Console.WriteLine(outItem.Name);  
}

// Bemeneti eszközök lekérdezése
IReadOnlyCollection<AudioDevice> inDevices = OwnAudio.InputDevices;
foreach(AudioDevice inItem in inDevices)
{
    Console.WriteLine(inItem.Name);  
}
```

### 3. Bemeneti és kimeneti beállítások konfigurálása

Létrehozhatunk egyéni konfigurációt vagy használhatjuk az alapértelmezett beállításokat:

```csharp
// Kimeneti beállítások
AudioEngineOutputOptions audioEngineOptions = new AudioEngineOutputOptions(
    device: OwnAudio.DefaultOutputDevice,
    channels: OwnAudioEngine.EngineChannels.Stereo,
    sampleRate: OwnAudio.DefaultOutputDevice.DefaultSampleRate,
    latency: OwnAudio.DefaultOutputDevice.DefaultHighOutputLatency
);

// Bemeneti beállítások
AudioEngineInputOptions audioInputOptions = new AudioEngineInputOptions(
    device: OwnAudio.DefaultInputDevice,
    channels: OwnAudioEngine.EngineChannels.Mono,
    sampleRate: OwnAudio.DefaultInputDevice.DefaultSampleRate,
    latency: OwnAudio.DefaultInputDevice.DefaultLowInputLatency
);
```

### 4. A SourceManager konfigurálása

A SourceManager az OwnAudio API központi komponense, amely kezeli a hang lejátszását és feldolgozását:

```csharp
// SourceManager beállítása
SourceManager.OutputEngineOptions = audioEngineOptions;
SourceManager.InputEngineOptions = audioInputOptions;
SourceManager.EngineFramesPerBuffer = 512;

// SourceManager példány megszerzése
var sourceManager = SourceManager.Instance;

// Eseménykezelők hozzáadása
sourceManager.StateChanged += OnStateChanged;
sourceManager.PositionChanged += OnPositionChanged;

// Hangfájl hozzáadása és lejátszása
sourceManager.AddOutputSource(AudioFile);
sourceManager.Play();
```

## Eseménykezelés

Az OwnAudio API több eseményt is biztosít a lejátszás állapotának nyomon követésére:

- **StateChanged**: Akkor aktiválódik, amikor a lejátszás állapota megváltozik (pl. lejátszás, szünet, leállítás).
- **PositionChanged**: Akkor aktiválódik, amikor a lejátszási pozíció megváltozik.

## Összefoglalás

Az OwnAudio API egy erőteljes és rugalmas megoldást kínál hangfájlok kezelésére és lejátszására különböző platformokon. Az API használata egyszerű, és lehetőséget nyújt a fejlesztőknek a hangrendszer részletes beállítására is.

Jó programozást!!
