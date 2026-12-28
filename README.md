# Godot 4.8, custom build

This is my unofficial fork of [Godot](https://github.com/godotengine/godot). It's 4.8-stable with a handful of small engine changes I needed for my own projects. It isn't made or supported by the Godot team, so if you're looking for the real engine, go to [godotengine.org](https://godotengine.org).

Apart from the changes below it's the same as official 4.8, and projects open in either one.

Windows builds (the editor and release export templates) are on the [releases page](https://github.com/YusufA0906/godot/releases/tag/4.8-stable-custom).

## What I changed

Everything is in a single commit on the `custom-4.8-stable` branch. Each change is marked with a `// custom:` comment, so they're easy to find with a search.

**The shader baker also bakes `.gdshader` files.** When you export, Godot pre-compiles the shaders inside saved materials, but it skips a plain `.gdshader` that a script turns into a material at run time. That shader then compiles on the player's machine the first time it's drawn, which shows up as a stutter. This build bakes those too. (`editor/export/shader_baker/shader_baker_export_plugin.cpp`)

**Jolt can build big concave shapes in the background.** Large `ConcavePolygonShape3D` meshes like terrain take a while to build, and Jolt normally does it the first time the shape is used, which can cause a hitch. Set `physics/jolt_physics_3d/collisions/concave_prebuild_min_faces` to a face count, and any shape at least that big gets built on a worker thread as soon as its data is set. It defaults to `0`, which turns this off, so Jolt behaves the same as stock Godot unless you set it. (`modules/jolt_physics/`)

**Scripts can call `Material.get_shader_rid()`.** The method already existed in the engine, but it wasn't exposed to scripts. I needed it to get at the shader that a built-in material like `StandardMaterial3D` generates, so I could bake it ahead of time. (`scene/resources/material.cpp`)

**A `custom_engine` feature tag.** `OS.has_feature("custom_engine")` returns `true` on this build, so a project can check what it's running on:

```gdscript
if OS.has_feature("custom_engine"):
    print("Running on the custom 4.8 build")
```

(`core/os/os.cpp`)

**Shader cache misses say which shader they were.** Run with `--verbose` and each cache miss prints the shader's uniforms and the start of its code. I used this to track down the shaders the baker was missing. (`servers/rendering/renderer_rd/shader_rd.cpp`)

## Exporting with it

Unzip `godot-4.8-custom-templates-windows-x86_64.zip`. Then, in Project → Export → Windows Desktop, set Custom Template → Release to `godot.windows.template_release.x86_64.exe`.

I've only built the release template, so Export With Debug won't work until you build a debug one yourself (`target=template_debug`).

## Building it

It builds the same way as [official Godot on Windows](https://docs.godotengine.org/en/stable/engine_details/development/compiling/compiling_for_windows.html). You need Visual Studio, Python and SCons, plus the Direct3D 12 dependencies (`python misc/scripts/install_d3d12_sdk_windows.py`).

```powershell
git clone -b custom-4.8-stable https://github.com/YusufA0906/godot.git
cd godot
python -m SCons platform=windows target=editor accesskit=no d3d12=yes
python -m SCons platform=windows target=template_release accesskit=no d3d12=yes
```

If SCons says the Direct3D 12 dependencies are missing even though you've installed them, give it the paths directly:

```powershell
python -m SCons platform=windows target=editor accesskit=no d3d12=yes mesa_libs=$env:LOCALAPPDATA\Godot\build_deps\mesa agility_sdk_path=$env:LOCALAPPDATA\Godot\build_deps\agility_sdk
```

The builds end up in `bin/`.

## Also by me

[Godot Dev Tools](https://github.com/YusufA0906/godot-dev-tools) is a set of twelve add-ons I made alongside this: an in-game inspector, a cutscene sequencer, photo mode, bug reports and more. They work on official 4.8 too.

## License

Godot is MIT licensed ([LICENSE.txt](LICENSE.txt)), and so are my changes. Third-party notices are in [COPYRIGHT.txt](COPYRIGHT.txt). "Godot" and the Godot logo are trademarks of the Godot Foundation, and this fork isn't affiliated with it.
