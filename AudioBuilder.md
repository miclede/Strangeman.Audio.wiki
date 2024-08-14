# AudioBuilder Class Documentation

The `AudioBuilder` class provides a fluent interface for constructing and playing audio using specified configurations. It interacts with the `AudioManager` to manage audio playback, allowing for detailed control over positioning, delay, repetition, and more.

## Classs Definition
```csharp
namespace AudioHelper.Core
{
    public class AudioBuilder
    { ... }
}
```

## Table of Contents

* [Fields](#fields)
* [Methods](#methods)
* [Additional Information](#additional-information)
* [See Also](#see-also)

## Fields

- **AudioManager**
  - `_audioManager`: The `AudioManager` instance used to manage and retrieve audio emitters.

- **AudioData**
  - `_audioData`: The `AudioData` object defining the audio clip and settings to be played.

- **Positioning**
  - `_followTransform`: The `Transform` object that the audio emitter will follow if using the `FollowTransform` positioning style.
  - `_manualPosition`: The manual position where the audio emitter will be placed.
  - `_offsetPosition`: The offset to be applied to the position of the audio emitter.

- **Playback Settings**
  - `_playDelay`: The delay before the audio starts playing.
  - `_repetitionCount`: The number of times the audio should be repeated.
  - `_currentEmitter`: The current `AudioEmitter` being used.
  - `_positioningStyle`: The positioning style of the audio (`FollowTransform` or `ManualPosition`).

## Methods

- **WithRepetition(int repCount)**
  - Sets the number of times the audio should be repeated.
  
- **WithDelay(float playDelay)**
  - Sets the delay before the audio starts playing.

- **WithAudioData(AudioData audioData)**
  - Assigns the `AudioData` to be used for playback. Throws an exception if `audioData` is null.

- **WithPosition(Vector3 targetPosition)**
  - Sets the manual position for the audio emitter.

- **WithTransform(Transform targetTransform)**
  - Assigns a `Transform` for the audio emitter to follow.

- **WithOffset(Vector3 offset)**
  - Sets the offset to be applied to the position of the audio emitter.

- **WithPositioningStyle(AudioPositioningStyle audioPositioningStyle)**
  - Specifies the positioning style for the audio emitter.

- **Play()**
  - Starts playback of the audio with the configured settings. If no `AudioData` is assigned or if the `AudioManager` cannot play the audio, an error is logged.

- **Stop()**
  - Stops the playback of the current audio emitter if it is active.

- **NeedCoroutine()**
  - Determines if a coroutine is needed based on the play delay and repetition count.

## Additional Information

- **Positioning Styles**: The `AudioPositioningStyle` enum allows you to choose between positioning the audio emitter manually or having it follow a specified `Transform`. This flexibility is useful for different audio placement scenarios.
- **Error Handling**: The `Play` method includes error handling to ensure that the `AudioManager` is accessible and that valid `AudioData` is provided before attempting playback.

## See Also

- [AudioManager Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioManager)
- [AudioData Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioData)
- [Unity Manual: Audio](https://docs.unity3d.com/Manual/Audio.html)
- [ServiceLocator Documentation](https://github.com/miclede/Strangeman.Utils/wiki/ServiceLocator)
