# AudioEmitter Class Documentation

The `AudioEmitter` class manages the playback of audio in Unity. It utilizes the `AudioSource` component to play audio clips based on the configuration provided by the `AudioData`. The class handles playback, stopping, and initialization, including configuring audio settings and pooling.

## Class Definition
```csharp
namespace AudioHelper.Core
{
    [DisallowMultipleComponent]
    [RequireComponent(typeof(AudioSource))]
    public class AudioEmitter : MonoBehaviour
    { ... }
}
```

## Table of Contents

* [Fields](#fields)
* [Methods](#methods)
* [Additional Information](#additional-information)
* [See Also](#see-also)

## Fields

- **AudioSource**
  - `_audioSource`: The `AudioSource` component used for audio playback.

- **Coroutine**
  - `_playingCoroutine`: A reference to the coroutine managing audio playback.

- **AudioManager**
  - `_audioManager`: The `AudioManager` instance used to return the emitter to the pool.

- **AudioData**
  - `AudioData`: The `AudioData` object containing the configuration for the audio to be played.

## Methods

- **Awake()**
  - Initializes the `_audioSource` component if it is not already set.

- **Start()**
  - Retrieves the `AudioManager` instance using the `ServiceLocator`.

- **Play()**
  - Starts playback of the audio. If a playback coroutine is already running, it is stopped and restarted.

- **WaitForAudiotoEnd()**
  - Coroutine that waits until the audio has finished playing, then returns the emitter to the pool.

- **Stop()**
  - Stops audio playback and returns the emitter to the pool. Cancels any running playback coroutine.

- **Initialize(AudioData data)**
  - Configures the `AudioSource` with settings from the provided `AudioData`. This includes clip assignment, audio mixer group, playback settings, volume, pitch, and spatial settings.

## Additional Information

- **Initialization**: The `Initialize` method sets up the `AudioSource` with various audio settings, including volume, pitch, spatial blend, and custom rolloff curves. Ensure that `AudioData` is correctly assigned to fully configure the `AudioEmitter`.
- **Pooling**: The `AudioEmitter` is managed by an object pool to optimize performance and reduce memory overhead. It is returned to the pool once playback is complete.

## See Also

- [AudioManager Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioManager)
- [AudioData Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioData)
- [Unity Manual: AudioSource](https://docs.unity3d.com/Manual/script-AudioSource.html)
- [ServiceLocator Documentation](https://github.com/miclede/Strangeman.Utils/wiki/ServiceLocator)
