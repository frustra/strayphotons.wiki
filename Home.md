# Getting Started with Stray Photons

## Building Stray Photons

Most of Stray Photons' dependencies are included via git submodules, however there are several that will need to be installed manually:
- [Vulkan SDK](https://www.vulkan.org/tools) Version 1.2 or higher
- A C++20 compatible compiler (currently supported are MSVC 2019, MSVC 2022, Clang 12+, and GCC 11+)
- CMake Version 3.20 or higher
- Rust is optional for building the shared library
- Python 3 is used in the CI pipeline, but isn't required for development
- VSCode is recommended, however it is possible to build with CMake from the command line

### Downloading the source code

The easiest way to getting Stray Photons and all of its dependencies is through Git:

```
~/dev$ git clone https://github.com/frustra/strayphotons.git
~/dev$ cd strayphotons
~/dev/strayphotons$
```

Next, make sure you have all the latest submodule dependencies:

```
~/dev/strayphotons$ git submodule update --init
```

From here you can open up the `strayphotons` directory in VSCode, or continue building via command line.

### Building from VSCode

The project repository already include a basic workspace configuration to make working on Stray Photons easier.

After installing the recommended VSCode extensions, a CMake build variant can be selected. There are a few settings to choose from:
- **Build Type**: Debug, RelWithDebInfo, Release  
  For most purposes RelWithDebInfo is recommended. Debug will have faster build times, but can have low framerates.
- **Package Type**: Developer Build, Package Build  
  Package Build bundles assets into a single file, and is meant to be suitable for distribution. Developer Build is recommended for most purposes.
- **Tracy Profiler**: On, Off  
  The Tracy C++ Profiler is a powerful live debugging tool, however it rapidly consumes ram making longer play sessions an issue. This setting can remove it from the build.
- **Rust Shared Library**: On, Off  
  Rust library linking is supported, however this can be disable if Rust is not installed on the system.

Once the build variant is selected, CMake Configure will usually run automatically, however you can also manually reconfigure the project using `>CMake: Delete Cache and Reconfigure` in the Ctrl-Shift-P menu.

CMake Configure will download all the required project assets such as GLTF models, textures, and audio files.

The project can then be built using `>CMake: Build` in the Ctrl-Shift-P menu or the `F7` hotkey

### Building from Command Line

CMake Configure should be run inside of the `build/` subfolder, which you may need to create yourself:
```
~/dev/strayphotons$ mkdir build/
~/dev/strayphotons$ cd build
~/dev/strayphotons/build$
```

The project can then be configured using the following command and an optional set of build flags:
```
~/dev/strayphotons/build$ cmake .. -GNinja <build option flags>
```

Build Options:
- `-DCMAKE_BUILD_TYPE=` Debug, RelWithDebInfo, or Release (default: Debug)
- `-DSP_PACKAGE_RELEASE=` 0 or 1 (default: 0)
- `-DSP_ENABLE_TRACY=` 0 or 1 (default: 1)
- `-DSP_BUILD_RUST=` 0 or 1 (default: 1)

Ninja Build is the recommended build system for Stray Photons. See VSCode cmake variants for more info on build options.

The configure step will automatically download all the required project assets such as GLTF models, textures, and audio files.

The project can then be built by running Ninja build:
```
~/dev/strayphotons/build$ ninja
```

## Running Stray Photons

The project will generate a number of executables, however in this guide we are only concerned with `sp-vk` (or `sp-vk.exe`):
```
Usage:
  sp-vk [OPTION...]

  -h, --help                    Display help
  -m, --map arg                 Initial scene to load
      --size width height       Initial window size
      --no-vr                   Disable automatic XR/VR system loading
      --headless                Disable window creation and graphics initialization
      --with-validation-layers  Enable Vulkan validation layers
  -c, --command arg             Run a console command on init
```

A number of pee-defined launch configurations are available through the provided VSCode debugger launch.json.