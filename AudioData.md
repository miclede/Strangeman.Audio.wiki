# AudioData Class Documentation

The `AudioData` class is a `ScriptableObject` used to define and configure audio properties for playback in Unity. This class allows you to set up various audio settings including clip, mixer group, playback options, and spatial settings, providing a flexible way to manage audio assets.

## Class Definition
```csharp
namespace AudioHelper.Core
{
    [CreateAssetMenu(fileName = "$NEWAudioData", menuName = "Audio/Audio Data")]
    public class AudioData : ScriptableObject
    { ... }
}
```

## Table of Contents

* [Fields](#fields)
* [Properties](#properties)
* [Editor-Only Features](#editor-only-features)
* [Additional Information](#additional-information)
* [See Also](#see-also)

## Fields

- **Audio Clip and Mixer Group**
  - `clip`: The audio clip to be played.
  - `mixerGroup`: The audio mixer group associated with the clip.

- **Playback Settings**
  - `loop`: Determines if the audio should loop.
  - `playOnAwake`: Specifies if the audio should play automatically on awake.
  - `bypassEffects`: If true, the audio will bypass any effects.
  - `bypassListenerEffects`: If true, the audio will bypass listener effects.
  - `bypassReverbZones`: If true, the audio will bypass reverb zones.
  - `frequentAudio`: Indicates if the audio is frequently used.

- **Adjustable Ranges**
  - `priority`: The priority of the audio, affecting its playback relative to other sounds.
  - `volume`: The volume of the audio, with a min-max range.
  - `pitch`: The pitch of the audio, with a min-max range.
  - `stereoPan`: The stereo pan of the audio, with a min-max range.
  - `spatialBlend`: The spatial blend of the audio, with a min-max range.
  - `reverbZoneMix`: The reverb zone mix of the audio, with a min-max range.

- **Spatial Settings and Rolloff**
  - `dopplerLevel`: The doppler effect level of the audio, with a min-max range.
  - `spread`: The spread of the audio in degrees.
  - `volumeRollOffMode`: The rolloff mode for audio volume.
  - `customCurve`: A custom curve for rolloff, applicable if the rolloff mode is set to Custom.
  - `minDistance`: The minimum distance at which the audio is heard at full volume.
  - `maxDistance`: The maximum distance at which the audio is heard.

- **Audio Listener Settings**
  - `ignoreAudioListenerPause`: If true, the audio will not be paused when the audio listener is paused.

## Properties

- **Clip**: Gets the audio clip assigned to this data.
- **MixerGroup**: Gets the audio mixer group assigned to this data.
- **Loop**: Gets the loop setting for this audio.
- **PlayOnAwake**: Gets the play on awake setting for this audio.
- **BypassEffects**: Gets the bypass effects setting for this audio.
- **BypassListenerEffects**: Gets the bypass listener effects setting for this audio.
- **BypassReverbZones**: Gets the bypass reverb zones setting for this audio.
- **FrequentAudio**: Gets the frequent audio setting.
- **Priority**: Gets the priority of the audio.
- **Volume**: Gets the volume level, adjusted for frequent audio.
- **Pitch**: Gets the pitch level, adjusted for frequent audio.
- **StereoPan**: Gets the stereo pan level, adjusted for frequent audio.
- **SpatialBlend**: Gets the spatial blend level, adjusted for frequent audio.
- **ReverbZoneMix**: Gets the reverb zone mix level, adjusted for frequent audio.
- **DopplerLevel**: Gets the doppler level, adjusted for frequent audio.
- **Spread**: Gets the spread angle for spatial audio.
- **VolumeRollOffMode**: Gets the rolloff mode for audio volume.
- **CustomCurve**: Gets the custom curve for rolloff, if applicable.
- **MinDistance**: Gets the minimum distance for rolloff.
- **MaxDistance**: Gets the maximum distance for rolloff.
- **IgnoreAudioListenerPause**: Gets the ignore audio listener pause setting.

## Editor-Only Features

- **IsCustomRolloffSelected**: A method used in the Unity Editor to determine if the custom rolloff mode is selected.

## Additional Information

- **Custom Rolloff Curve**: If the `volumeRollOffMode` is set to `Custom`, you can define a custom `AnimationCurve` for audio rolloff. This allows for more precise control over how the audio fades out over distance.
- **Frequent Audio Flag**: The `frequentAudio` flag can be used to determine if an audio is used frequently and may impact how properties like volume and pitch are randomized.

## See Also

- [AudioEmitter Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioEmitter)
- [AudioManager Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioManager)
- [AudioHelperConfiguration Class Documentation](https://github.com/miclede/Strangeman.AudioHelper/wiki/AudioHelperConfiguration)
- [Unity Manual: Audio](https://docs.unity3d.com/Manual/Audio.html)
