# wavegrate

A waveform editing audio plugin (VST3) for music producers, built in C++ with JUCE.

The goal is to record or import a sound, reshape its waveform directly with the mouse, and drag the result back into your DAW as a WAV. Edits follow the project tempo without being locked to a grid.

## Working now

- Builds as a VST3 and a standalone app from one CMake project
- Loads in FL Studio on Windows and macOS

## First release

- [ ] Record audio from a mixer track
- [ ] See the recording as a waveform
- [ ] Select and chop sections with the mouse
- [ ] Drag the result out as a WAV

## Later

- Gain control
- Repeat, reverse, move, and time-stretch sections
- Edit frequency content, loudness, and individual samples
- Play edits back in time with the project
- Granular, filter, reverb, and distortion effects

## Build

You need CMake, Ninja, and a C++ compiler (Xcode on macOS, Microsoft's C++ Build Tools on Windows). On Windows, use the x64 Native Tools Command Prompt.

```
git clone --recurse-submodules https://github.com/yosefdenham/wavegrate.git
cd wavegrate
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The build installs the plugin for you:

- **macOS:** `~/Library/Audio/Plug-Ins/VST3`
- **Windows:** `C:\Program Files\Common Files\VST3\Dev` (create this folder first and give your account write access)

In FL Studio, open **Options > Manage plugins** and click **Find installed plugins**.

## License

GNU AGPLv3. See `LICENSE`. JUCE is included as a submodule under its own license.
