# Audio Helper Package

Welcome to the Audio Helper package wiki! This package provides a comprehensive audio management solution designed to streamline audio operations in Unity. Whether you're managing audio playback, configuring audio settings, or integrating with other systems, the Audio Helper package is here to simplify your audio workflow and enhance your project's audio capabilities.

## 📚 Table of Contents
* [Overview](#overview)
* [Installation](#installation)
* [Configuration](#configuration)
* [Usage](#usage)
* [Contributing](#contributing)
* [License](#license)

## Overview
The Audio Helper package offers a suite of tools and classes to manage and control audio in Unity projects. It includes features for configuring audio data, creating and managing audio emitters, and handling audio playback with advanced settings and persistence options. This package is designed to work seamlessly with Unity’s audio system and provides a robust framework for managing complex audio scenarios.

### Key Components
* AudioData: ScriptableObject for configuring audio clip settings.
* AudioBuilder: Fluent API for constructing and playing audio with flexible options.
* AudioEmitter: Component for managing audio playback and pooling.
* AudioManager: Central manager for handling audio emitters, pooling, and scene-based audio management.
* AudioHelperConfiguration: Configuration asset for setting up audio manager persistence and pool settings.

## Installation
## Installation
Option 1: Add to Unity from Package Manager:

Step 1.
```
https://github.com/miclede/Strangeman.Utils.git
```
Step 2.
```
https://github.com/miclede/Strangeman.AudioHelper.git
```

Option 2: from manifest.json:
```
"com.strangeman.utils": "https://github.com/miclede/Strangeman.Utils.git",
"com.strangeman.audiohelper": "https://github.com/miclede/Strangeman.AudioHelper.git"
```

Option 3: .unitpackage from releases:
```
https://github.com/miclede/Strangeman.AudioHelper/releases
```

Step 3: After Import (optional).
- Navigate to Tools/Strangeman/Setup Audio Helper
- Choose your project Directory
- Press Create Assets
- Press Get Example Scene

## Usage

### Basic Usage
   1. **Create an AudioData Asset**: Configure your audio settings by creating an AudioData asset from the Unity editor menu (Assets > Create > Audio > Audio Data).
   2. **Setup AudioHelperConfiguration**: Configure the AudioHelperConfiguration asset for your project’s audio needs, including persistence and pool settings.
   3. **Build and Play Audio**: Use the AudioBuilder to construct and play audio with various settings:
```csharp
new AudioBuilder()
    .WithAudioData(yourAudioData)
    .WithPosition(new Vector3(0, 0, 0))
    .WithDelay(1f)
    .Play();
```
This approach allows you to set up the audio's position, delay, and other parameters dynamically before playback.

## Configuration
### AudioHelperConfiguration
   * ManagerPersistence: Configures how the AudioManager persists across scenes.
   * AudioManagerPersistencePrefab: Prefab for the AudioManager instance.
   * AudioEmitterPrefab: Prefab for the AudioEmitter instances.
   * CollectionCheck: Whether to perform collection checks on the pool.
   * DefaultCapacity: Initial capacity of the audio pool.
   * MaxPoolSize: Maximum size of the audio pool.
   * MaxAudioInstances: Maximum number of concurrent audio instances.
   * StopAudioOnSceneLoad: Whether to stop audio when a new scene is loaded.
   * AllowsAudioOnLoad: Scenes where audio should continue playing.

## Contributing
I welcome contributions to all my packages! If you have suggestions, bug reports, or code improvements, please open an issue or submit a pull request here on GitHub.

## License
This package is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or distribute this software, either in source code form or as a compiled binary, for any purpose, commercial or non-commercial, and by any means.

In jurisdictions that recognize copyright laws, the author or authors of this software dedicate any and all copyright interest in the software to the public domain. We make this dedication for the benefit of the public at large and to the detriment of our heirs and successors. We intend this dedication to be an overt act of relinquishment in perpetuity of all present and future rights to this software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to http://unlicense.org/
Anti-War Crimes Clause

The code provided in this repository may not be used to commit, support, or facilitate war crimes, crimes against humanity, or any other acts of violence that violate international humanitarian laws.