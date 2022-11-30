### Deployment modes

There are are two ways to deploy this plugin.

 - prebuild jar
 - building from source

Prebuild jar is currently available for the following platforms:
 - x86 GNU/Linux

Windows support is in the [TODO list](https://github.com/WcaleNieWolny/ProjectAyaya) however it is currently not implemented.

### supported prebuild jar platforms deployment
 
If you are running a Linux system it should be as simple as downloading the latest nightly build from [the release page](https://github.com/WcaleNieWolny/ProjectAyaya/releases/tag/nightly) or from [actions tab](https://github.com/WcaleNieWolny/ProjectAyaya/actions).

### How to build build from source

This guide will be for the GNU/Linux x86 system however it will include tips on how to do this on other platforms.

### Requirements

* [ffmpeg](https://ffmpeg.org/)
* [rust stable build tools](https://github.com/rust-lang/rustup)
* [make](https://www.gnu.org/software/make/)
* java 17 (I would recommend using [SDKMAN](https://sdkman.io/))

### How to get required dependency
It depends on your system. I will start with ffmpeg. [The ffmpeg crate wiki](https://github.com/zmwangx/rust-ffmpeg/wiki/Notes-on-building) has some useful information on how to build the project however I did not found that to be useful. 

For [arch](https://archlinux.org/) based system I believe that this will install ffmpeg
```
sudo pacman -S ffmpeg-full
```

For [ubuntu](https://ubuntu.com/) based systems this should work fine
```
sudo apt install -y libavcodec-dev libavformat-dev libavutil-dev libavfilter-dev libavdevice-dev
```

Make is also very platform dependent but for arch based system this command will install it
```
sudo pacman -S make
```

if you are running a ubuntu based machine please follow [this tutorial](https://www.geeksforgeeks.org/how-to-install-make-on-ubuntu/) on how to download make

Rustup is documented [here](https://rust-lang.github.io/rustup/installation/index.html)

Java is very platform dependent so I will not be covering. Just google it.

### How to compile jar ON GNU/LINUX x86
- clone the project with `git clone https://github.com/WcaleNieWolny/ProjectAyaya.git`
- cd into that dir with `cd ProjectAyaya`
- run `make`
- go to `/minecraft/build/libs` and use the `minecraft-1.0-SNAPSHOT-dev-all.jar` as the plugin jar