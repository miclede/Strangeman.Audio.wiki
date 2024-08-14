# AudioHelperRuntimeBootstrapper Class Documentation

The `AudioHelperRuntimeBootstrapper` class is a static utility used to initialize the `AudioManager` at runtime before any scene is loaded. This class ensures that the audio system is properly set up based on the configuration specified in `AudioHelperConfiguration`. It handles the persistence strategy for the `AudioManager` to maintain its state across scenes.

## Class Definition
```csharp
namespace AudioHelper.Core
{
    public static class AudioHelperRuntimeBootstrapper
    {
        [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
        public static void BootstrapAudioManager()
        { ... }
    }
}
```

## Table of Contents

* [Methods](#methods)
* [Additional Information](#additional-information)
* [See Also](#see-also)

## Methods

- **BootstrapAudioManager()**
  - **Attributes**: `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]`
  - **Description**: This method is called automatically before any scene is loaded. It initializes the `AudioManager` based on the configuration settings. If the configuration is missing, it logs an error and halts the initialization. If the `ManagerPersistence` is set to `RuntimeBootstrap`, it instantiates the `AudioManagerPersistencePrefab` and ensures it persists across scenes.

## Additional Information

- **Configuration Dependency**: The `BootstrapAudioManager` method relies on `AudioHelperConfiguration` to determine the initialization settings for the `AudioManager`. Ensure that a valid configuration is present in the Resources folder for proper initialization.
- **Error Handling**: If no configuration is found, an error message is logged, and the initialization process is stopped.
- **Persistence**: The method checks the `ManagerPersistence` setting. If set to `RuntimeBootstrap`, it will instantiate the specified prefab and make it persist across scenes using `DontDestroyOnLoad`.

## See Also

- [AudioHelperConfiguration Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioHelperConfiguration)
- [AudioManager Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioManager)
- [Unity Manual: RuntimeInitializeOnLoadMethod Attribute](https://docs.unity3d.com/ScriptReference/RuntimeInitializeOnLoadMethodAttribute.html)
- [Unity Manual: DontDestroyOnLoad](https://docs.unity3d.com/ScriptReference/Object.DontDestroyOnLoad.html)
