# Installation
As of right now, my fork of FortnitePorting-linux does not have a prebuilt executable, and you will have to build it yourself.

## Building from Source

Fortnite Porting requires the [.NET SDK](https://dotnet.microsoft.com/download) to build.

Clone the repository with its submodules:

```git clone https://github.com/PRIZM-sys/FortnitePorting-linux --recursive```

From FortnitePorting-linux/src/, publish a self-contained build:

```dotnet publish FortnitePorting -c Release --self-contained -r linux-x64 -o "./Release" -p:PublishSingleFile=true -p:DebugType=None -p:DebugSymbols=false -p:IncludeNativeLibrariesForSelfExtract=true```

This will create a single executable file in FortnitePorting-linux/src/Release/. I suggest moving it from the Release folder to somewhere like Documents.

# Usage

## Starting the app
When starting the app for the first time, make sure you set *every* path to be exclusive to *your* computer. Set it to *your* Fortnite installation, *your* preferred asset path, etc. Else FortnitePorting will assume you use Windows paths and fail.

## Plugins
Note: Some Blender installs simply refuse to recognize the library `zstandard`. This is needed for the Blender plugin. If you run across a `No module named zstandard` error, install the Flatpak version of Blender. The compressed install of Bforartists works fine out of the box, and I'm not sure about other forks' functionality.

***

In its current state, FortnitePorting-linux cannot automatically install either plugin, and you'll need to install them manually.

For the Blender plugin, you can either:
- Go to [Releases](https://github.com/PRIZM-sys/FortnitePorting-linux/releases) and download `fortnite-porting.zip`, or
- Download the source code, navigate to `/Plugins/Blender` and compress `fortnite-porting` into a .zip file.
You then need to open Blender, and drag-and-drop the .zip file into Blender like any other legacy plugin. 

You **must** activate the plugin, else it won't work. The `fortnite-porting.zip` file is the same as if you were to download the source code and .zip it yourself, however I'll include it in releases until I restore the automatic install feature.

I don't personally have Unreal Engine, and I'm not sure my computer would appreciate me trying to run it, so I'm unsure on how well the UE plugin will hold up.

**This is solely a workaround until I figure out how to make this app recognize the programs on Linux and install their respective plugins.**