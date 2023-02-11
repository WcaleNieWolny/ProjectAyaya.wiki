### What is windows bootstrap?
It is a piece of code responsible for loading the main native library. Downloading FFmpeg on windows is complicated and the [guide](https://github.com/WcaleNieWolny/ProjectAyaya/wiki/Windows-FFMPEG-guide) is quite long. The main purpose of this bootstrap is to make using this plugin on windows easier.

### What platforms are supported?
Windows X86_64 (Any Intel/AMD from the last 10 years), ARM is not supported

### How to use it?
Set `useWindowsBootstrap` in the `config.yml` to true and you should be good to go.

### How does it work?
When server starts it will check if config value `useWindowsBootstrap` is true. If that is the case it proceeds to load the bootstrap DLL. Then it downloads [prebuild FFmpeg zip](https://github.com/BtbN/FFmpeg-Builds/releases/tag/latest) and unzips it into plugin folder, then it loads main lib with the downloaded FFmpeg. 