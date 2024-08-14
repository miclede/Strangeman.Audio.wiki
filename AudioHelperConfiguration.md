# AudioHelperConfiguration Class Documentation

The `AudioHelperConfiguration` class is a `ScriptableObject` used to configure various settings for the audio system in Unity. It defines how the `AudioManager` should behave in terms of persistence, pooling, and scene management. This configuration is crucial for setting up the audio environment and ensuring proper management of audio resources.

## Class Definition
```csharp
namespace AudioHelper.Core
{
    //Create from Tools/Strangeman/Audio Helper Wizard
    public class AudioHelperConfiguration : ScriptableObject
    { ... }
}
```

## Table of Contents

* [Fields](#fields)
* [Properties](#properties)
* [Static Properties](#static-properties)
* [Methods](#methods)
* [Additional Information](#additional-information)
* [See Also](#see-also)

## Fields

- **AudioManagerPersistence**
  - `_managerPersistence`: Defines the persistence strategy for the `AudioManager` (e.g., no persistence, scene persistence, runtime bootstrap).

- **GameObject**
  - `_audioManagerPersistencePrefab`: Prefab for the `AudioManager` that persists across scenes.

- **AudioEmitter**
  - `_audioEmitterPrefab`: Prefab for the `AudioEmitter` used in the audio system.

- **Boolean**
  - `_collectionCheck`: Flag indicating whether to perform collection checks in the object pool.

- **Integers**
  - `_defaultCapacity`: Default capacity for the audio emitter pool.
  - `_maxPoolSize`: Maximum size of the audio emitter pool.
  - `_maxAudioInstances`: Maximum number of simultaneous audio instances allowed.

- **Boolean**
  - `_stopAudioOnSceneLoad`: Flag indicating whether to stop all audio on scene load.

- **List**
  - `_allowsAudioOnLoad`: List of scenes where audio is allowed to continue loading.

## Properties

- **AudioManagerPersistence**
  - `ManagerPersistence`: Gets the persistence strategy for the `AudioManager`.

- **GameObject**
  - `AudioManagerPersistencePrefab`: Gets the prefab for the `AudioManager` that persists across scenes.

- **AudioEmitter**
  - `AudioEmitterPrefab`: Gets the prefab for the `AudioEmitter`.

- **Boolean**
  - `CollectionCheck`: Gets the flag indicating whether to perform collection checks.

- **Integers**
  - `DefaultCapacity`: Gets the default capacity for the audio emitter pool.
  - `MaxPoolSize`: Gets the maximum size of the audio emitter pool.
  - `MaxAudioInstances`: Gets the maximum number of simultaneous audio instances allowed.

- **Boolean**
  - `StopAudioOnSceneLoad`: Gets the flag indicating whether to stop all audio on scene load.

- **List**
  - `AllowsAudioOnLoad`: Gets the list of scenes where audio is allowed to continue loading.

## Static Properties

- **AudioHelperConfiguration**
  - `Asset`: Provides access to the singleton instance of the `AudioHelperConfiguration` loaded from the Resources folder.

## Methods

- **SetManagerPersistencePrefab(GameObject persistencePrefab)**
  - Sets the prefab used for the `AudioManager` persistence.

- **SetAudioEmitterPrefab(AudioEmitter emitterPrefab)**
  - Sets the prefab used for the `AudioEmitter`.

## Additional Information

- **Initialization**: The `AudioHelperConfiguration` is designed to be set up using the Unity Editor, where you configure the various fields according to your audio management needs.
- **Resources Folder**: Ensure that an instance of `AudioHelperConfiguration` is placed in the Resources folder to be accessed by the `Asset` property.

## See Also

- [AudioManager Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioManager)
- [AudioEmitter Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioEmitter)
- [Unity Manual: ScriptableObject](https://docs.unity3d.com/Manual/class-ScriptableObject.html)
- [ServiceLocator Documentation](https://github.com/miclede/Strangeman.Utils/wiki/ServiceLocator)
