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

The project will generate a number of executables, however in this guide we are only concerned with `sp-vk` and `sp-test`:
```
Stray Photons Game Engine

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

`sp-test` is a special test environment variant of `sp-vk` that runs windowless, and accepts a script file as input.
In the test environment, all threads run in lock-step, and are required to be manually advanced by running `stepgraphics [count]`, `stepphysics [count]`, and `steplogic [count]` commands.
The input script file contains a list of console commands to be run, and execution will stop when the console execution queue is empty.
```
Stray Photons Game Engine Test Environment

Usage:
  sp-test [OPTION...] <script-file>

  -h, --help                    Display help
      --size width height       Initial window size
      --headless                Disable window creation and graphics initialization
      --with-validation-layers  Enable Vulkan validation layers
  -c, --command arg             Run a console command on init
```

For both executables, the startup order is as follows:
1. `--command` commands are executed
1. If not `--headless`, Graphics is initialized using `--size` or 1080p by default
1. If not `--no-vr`, the XR Runtime is loaded
1. The `player` and `bindings` scenes are loaded
1. If in test mode, commands from `script-file` are queued in the console
1. If a `--map` is provided, that scene is loaded, else the `menu` scene is loaded.

A number of pre-defined launch configurations are available through the provided VSCode debugger launch.json.

### Default Input Bindings<table>

<tr><th>In-Game Bindings</th><th>System Bindings</th></tr>
<tr><td>

| Key           | Player Action         |
|---------------|-----------------------|
| Escape        | Open Menu, Back       |
| W             | Move Forward          |
| D             | Move Right            |
| A             | Move Left             |
| S             | Move Back             |
| Left Control  | Move Down             |
| Left Shift    | Sprint                |
| Space         | Jump                  |
| E             | Grab Item             |
| R             | Rotate Interaction    |
| F             | Toggle Flashlight     |
| P             | Place/Grab Flashlight |
| V             | Toggle Noclip         |
| Q             | Toggle Editor Tray    |

</td><td>

| Key          | Command Value                                         |
|--------------|-------------------------------------------------------|
| Backtick (`) | Toggle Console                                        |
| F1           | Toggle Editor (Inspects entity under crosshair)       |
| F2           | Open Tracy Profiler (only first instance can connect) |
| F5           | Reload current scene, preserving player position      |
| F6           | Reload current scene and reload player                |
| F7           | Reload Vulkan shaders                                 |

</td></tr> </table>

### Loading Scenes

In Stray Photons scenes are large collections of entities that make up a world or map.
A single scene represents a chunk of the world that can pop in and out atomically as it is loaded and unloaded.
Scenes can define connection points to request another scene be attached, or scenes can be manually added by the user.

A small list of scenes is available to select from the Esc Key Menu. Scenes are defined in `assets/scenes/*.json`, where there are many more test scenes and examples available.
You can load any scene from the console using the following command:

```
loadscene <scene_name>
```

Examples:
```
loadscene sponza
loadscene life
loadscene test1
loadscene menu
```

The default scene `menu`, defines a scene connection to `station-center` (which in this example is active based on a player proximity trigger and the door open state).
This continues in a chain of scene connections that allows for a full game world to be created without any loading screens.

The default space station demo layout is defined using the following scenes:
```
         game_state (referenced by all)             menu - station-center
                                                                 |
   ... - blackhole5 - blackhole6 - blackhole7 - blackhole8 - blackhole1 - blackhole2 - blackhole3 - blackhole4 - blackhole5 - ...
```

You can "fast-travel" to a point in the station by running the `loadscene blackhole2` command for example.

Multiple scenes can also be loaded at once with overlapping entity definitions. This allows entities to be overwritten and have state shared between scenes.
And example of this can be seen in the `test1` + `test1-override` demo scenes:

```
loadscene test1
# Add/Remove test1-override scene without unloading other active scenes
addscene test1-override
removescene test1-override
```

When scenes are loaded, they are placed at a matching scene connection in one of the already loaded scenes, or at the world origin if no connection points are found. Scenes loaded via the console will stay loaded until removed via console, while scenes requested via connection point will be unloaded once there are no more active connections.