### Deployment modes

There are are two ways to deploy this plugin.

 - prebuild jar
 - building from source

Prebuild jar is currently available for the following platforms:
 - x86 GNU/Linux
 - x86 Windows 10 (tested on 10, 11 __should__ work)

Windows support is implemented, if out want to use is you should follow [this guide](https://github.com/WcaleNieWolny/ProjectAyaya/wiki/Windows-FFMPEG-guide) (**RECOMMENDED WAY**) or use [Windows bootstrap](https://github.com/WcaleNieWolny/ProjectAyaya/wiki/Windows-FFmpeg-bootstrap) in order to get the required dependencies 

### Prebuild jar requirements
 - [FFmpeg](https://ffmpeg.org/)

### Prebuild jar deployment
There are 2 versions of prebuild jar:
 - Stable (Out of date build that does not include any braking changes that could crash production env) 
 - [Nightly](https://github.com/WcaleNieWolny/ProjectAyaya/releases/tag/nightly) (Build from latest commit. Could include braking changes, however it will have more bug fixes)

Download the preferred plugin from [here](https://github.com/WcaleNieWolny/ProjectAyaya/releases) and put in plugins folder

### Supported prebuild jar platforms deployment
 
If you are running a Linux system it should be as simple as downloading the latest nightly build from [the release page](https://github.com/WcaleNieWolny/ProjectAyaya/releases/tag/nightly) or from [actions tab](https://github.com/WcaleNieWolny/ProjectAyaya/actions).

### How to build build from source

This guide will be for the GNU/Linux x86 system however it will include tips on how to do this on other platforms.

If you are trying to compile this from windows it will require [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
Compiling natively in windows is not tested. If you succeeded to compile it natively in windows please create a PR/issue with details how did you did that.

### Requirements

* [FFmpeg](https://ffmpeg.org/)
* [rust stable build tools](https://github.com/rust-lang/rustup)
* [make](https://www.gnu.org/software/make/)
* [docker](https://www.docker.com/) (only when cross compiling for windows)
* [cross](https://github.com/cross-rs/cross) (only when cross compiling for windows)
* java 17 (I would recommend using [SDKMAN](https://sdkman.io/))

### How to get required dependency
It depends on your system. However bellow there are some commands. 

**Installing FFmpeg:**

[The FFmpeg crate wiki](https://github.com/zmwangx/rust-ffmpeg/wiki/Notes-on-building) has some useful information on how to build the project however I did not found that to be useful. 

For [arch](https://archlinux.org/) based system I believe that this will install FFmpeg
```
sudo pacman -S ffmpeg-full
```

For [ubuntu](https://ubuntu.com/) based systems this should work fine
```
sudo apt install -y libavcodec-dev libavformat-dev libavutil-dev libavfilter-dev libavdevice-dev
```

For [gentoo](https://www.gentoo.org/) follow [this](https://wiki.gentoo.org/wiki/FFmpeg) guide

Make is also very platform dependent but for arch based system this command will install it
```
sudo pacman -S make
```
**Installing make:**

if you are running a ubuntu based machine please follow [this tutorial](https://www.geeksforgeeks.org/how-to-install-make-on-ubuntu/) on how to download make

For gentoo run
```
sudo emerge --ask sys-devel/make
```

**Installing other dependencies:**

Rustup is documented [here](https://rust-lang.github.io/rustup/installation/index.html)

Java is very platform dependent so I will not be covering. Just google it.

### How to compile jar ON GNU/LINUX x86
- clone the project with `git clone https://github.com/WcaleNieWolny/ProjectAyaya.git`
- cd into that dir with `cd ProjectAyaya`
- run `make linux` or `make windows` (or both) and `make jar`
- go to `/minecraft/build/libs` and use the `minecraft-1.0-SNAPSHOT.jar` as the plugin jar

### Running on unsupported targets

There is a way to run this plugin on any target (that has FFmpeg support).
If you are running a UNIX based system (macOS, bsd, linux for arm, etc):
Similar commands need to be executed on windows

```
git clone https://github.com/WcaleNieWolny/ProjectAyaya.git
cd ProjectAyaya
cd ayaya_native
cd ..
cargo build --profile production
cd .. && make jar
```

In `/minecraft/build/libs` `minecraft-1.0-SNAPSHOT` will be created. This is the plugin jar.
In `/ayaya_native/target/production/libayaya_native.so` file will get created

Move both of these files to the plugins folder and add change the server startup command to look something like this
```
java -Djava.library.path=ABSOLUTE_PATH_TO_SERVER_PLUGIN FOLDER -Dme.wcaleniewolny.ayaya.unsafe=true -jar server.jar
```
This should enable unsafe native lib loading, and allow you to run this plugin on other platforms
