At this stage you have already (installed or compiled)[https://github.com/WcaleNieWolny/ProjectAyaya/wiki/Deployment] this plugin. Now you want to play a video in minecraft. This guide will cover basic usage of this plugin. 

**NOTE: This guide will not cover using the `Map Server` mode!**

First of all you need a video file. `mp4` are recommended, as other formats could cause problems. No matter what file format you use it __SHOULD WORK__.

### Downloading a video from youtube
Please use [youtube-dl](http://ytdl-org.github.io/youtube-dl/download.html) to download file from youtube.
Please note that from my experience using the released version is quite slow. I recommend cloning [the repo](https://github.com/ytdl-org/youtube-dl/) and running it using [this](https://github.com/ytdl-org/youtube-dl/#developer-instructions)

Also I strongly recommend using `--recode-video mp4` flag

### Where to put video files?
Put video files in `/SERVER_DIR/plugins/ProjectAyaya/video`

### How large should my screen be?

That depends. I include some example screen sizes depending on the video resolution.

 - 2160p (4K): 3840x2160 = 30x17
 - 1440p: 2560x1440 = 20x12
 - 1080p: 1920x1080 = 15x9
 - 720p: 1280x720 = 10x6
 - 480p: 854x480 = 7x4

### How to create a video screen?

- Start minecraft and join your server
- build a flat screen with the selected size (please see screenshot for example)

![image](https://user-images.githubusercontent.com/50914789/206468188-5bd3f4cf-c9dc-44f5-9eb4-c8c2d5c0e410.png)

- face the opposite direction of the screen

![image](https://user-images.githubusercontent.com/50914789/206469260-0a6f2211-8015-453a-b449-ee8c90498f88.png)

- Press the `F3` button

![image](https://user-images.githubusercontent.com/50914789/206469436-e61769dd-95f7-4601-95b1-b0c442997d21.png)

- You **SHOULD NOT** see more then 2 lines as your crosshair

- Locate the `Facing`

![image](https://user-images.githubusercontent.com/50914789/206470096-e69c36fb-58c6-456c-833c-1a1a76ac4ea9.png)

- Remember that as it will become important in a second

- go to left top corner and look at the corner

![image](https://user-images.githubusercontent.com/50914789/206468453-83248e35-f4e3-49ab-a8dc-a876add9185b.png)


- type `/video screen create NAME_OF_THE_SCREEN FACING_FROM_EARLIER `

- It should like something like that

![image](https://user-images.githubusercontent.com/50914789/206470942-1e05b399-0e42-43df-9566-c19a89c317b7.png)

- press the `tab` button (near `Q` on your keybord) and `space` button

- send the commend

- go to the down right corner and open chat

- press the upper arrow key

- It should look something like this
![image](https://user-images.githubusercontent.com/50914789/206471664-570e5db3-2cbd-42ff-88a1-6b9c4a786262.png)
![image](https://user-images.githubusercontent.com/50914789/206471908-820cbee5-295e-4344-b37f-9cbe8d9899b5.png)

(1 = first corner and 2 = second corner)

- press `tab` and send the command

- the final result should look something like this:
![image](https://user-images.githubusercontent.com/50914789/206472423-d7473549-1ad7-4e81-aaf2-f2c5ea6c0e35.png)

### Commands
For commands please type `/video help`. It will display all of the available commands 