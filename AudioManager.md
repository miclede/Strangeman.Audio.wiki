# AudioManager Class Documentation

The `AudioManager` class is a core component of the AudioHelper system, managing audio emitters and handling audio playback within the game. It provides functionalities for pooling audio emitters, tracking active emitters, and ensuring audio instances are efficiently managed. The class integrates with Unity's scene management to handle audio across scene loads based on the provided configuration.

## Class Definition
```csharp
namespace AudioHelper.Core
{
    [DefaultExecutionOrder(-1)]
    public class AudioManager : GlobalMonoService<AudioManager>
    { ... }
}
```

## Table of Contents

* [Methods](#methods)
* [Private Methods](#private-methods)
* [Object Pool Delegates](#object-pool-delegates)
* [Additional Information](#additional-information)
* [See Also](#see-also)

## Methods

- **CanPlayAudio(AudioData data)**
  - **Description**: Checks whether audio can be played based on the current count of active emitters for the specified `AudioData`. Returns `false` if the number of active instances exceeds the maximum allowed.

- **Get()**
  - **Description**: Retrieves an `AudioEmitter` instance from the pool.

- **ReturnToPool(AudioEmitter emitter)**
  - **Description**: Returns an `AudioEmitter` instance to the pool, making it available for reuse.

- **AddOrUpdateEmitterCount(AudioData audioData)**
  - **Description**: Increments the count of active emitters for the specified `AudioData`.

- **StopAllEmitters()**
  - **Description**: Stops all currently active audio emitters.

## Private Methods

- **InitializePool()**
  - **Description**: Initializes the object pool for `AudioEmitter` instances based on the configuration.

- **StopSoundOnSceneLoad(Scene scene, LoadSceneMode mode)**
  - **Description**: Stops all audio emitters when a new scene is loaded if the configuration allows for it.

- **OnEnable()**
  - **Description**: Subscribes to the scene loaded event to handle audio stopping on scene load.

- **OnDisable()**
  - **Description**: Unsubscribes from the scene loaded event.

## Object Pool Delegates

- **CreateAudioEmitter()**
  - **Description**: Creates a new `AudioEmitter` instance either from a prefab or a new GameObject.

- **OnTakeFromPool(AudioEmitter emitter)**
  - **Description**: Activates and adds the `AudioEmitter` to the list of active emitters.

- **OnReturnedToPool(AudioEmitter emitter)**
  - **Description**: Deactivates the `AudioEmitter`, updates the emitter count, and removes it from the active emitters list.

- **OnDestroyPoolObject(AudioEmitter emitter)**
  - **Description**: Destroys the `AudioEmitter` GameObject.

## Additional Information

- **Configuration Dependency**: The `AudioManager` relies on `AudioHelperConfiguration` for setup and initialization. Ensure a valid configuration is present in the Resources folder.
- **Scene Management**: Integrates with Unity's scene management to handle audio persistency and cleanup across scenes based on the configuration settings.
- **Pooling**: Utilizes an object pool to manage `AudioEmitter` instances efficiently, reducing the overhead of frequent instantiation and destruction.

## See Also

- [AudioHelperConfiguration Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioHelperConfiguration)
- [AudioEmitter Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioEmitter)
- [Unity Manual: SceneManager](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.html)
- [Unity Manual: Object Pooling](https://docs.unity3d.com/ScriptReference/Pool.ObjectPool_1.html)
