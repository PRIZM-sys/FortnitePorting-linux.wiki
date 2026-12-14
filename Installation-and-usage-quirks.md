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
Currently, the Blender plugin fails with "No module named zstandard" and I don't have the energy to fix it tonight. I'll update this when I fix it.

~~In its current state, FortnitePorting-linux cannot automatically install the Blender plugin for you, and I assume it can't install the UE plugin either.~~

~~For the Blender plugin, you can either:~~
~~- Go to Releases [add link in a second] and download `fortnite-porting.zip`, or~~
~~- Download the source code, navigate to `/Plugins/Blender` and compress `fortnite-porting` into a .zip file.~~
~~You then need to open Blender, and drag-and-drop the .zip file into Blender like any other legacy plugin.~~

~~I'm not sure how to install the UE plugin, I apologize.~~

~~**This is solely a workaround until I figure out how to make this app recognize the programs on Linux and install the respective plugins.**~~