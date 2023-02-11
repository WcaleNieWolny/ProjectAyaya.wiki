### What is X11 screen capture?
Screen capture is a way of showing your screen in minecraft. It allows to share your entire screen to others.

### Can I use this feature on windows?
No, unfortunately this is not possible. [FFmpeg has a way to capture screen on windows](https://ffmpeg.org/ffmpeg-devices.html#gdigrab) but from my experience it was laggy and could only do 3440x1440@20FPS so I decided that it would be better to not provide such horrible experience. I also have no idea how to implement this using WinAPI.

### How to use this?
Create a screen using the following formula
```
WIDTH = ceil(MONITOR_WIDTH / 128) (example: 3440 / 128 = 26.875, so width = 27)
HEIGHT = ceil(MONITOR_HEIGHT / 128) rounded up (example: 1440 / 128 = 11.25, so height = 12)
```
Next use the following command:
```
/video x11 SCREEN_NAME MONITOR_WIDTHxMONITOR_HEIGHT@FPS (optional useMapServer)
```
Example:
```
/video x11 screencap 3440x1440@10 -> share screen at minecraft screen "screencap" with width 3440 and height 1440 at 10 FPS
/video x11 screencap 3440x1440@10 true -> share screen at minecraft screen "screencap" with width 3440 and height 1440 at 10 FPS using mapServer
```

### "X11 screen creation went wrong!" What to do?
You probably passed a wrong details, or if you have more then 1 monitor the wrong one was picked to screen share. Try unplugging every monitor that you do not want to share, restart your PC, try again. If that does not work [report the issue](https://github.com/WcaleNieWolny/ProjectAyaya/issues/new)