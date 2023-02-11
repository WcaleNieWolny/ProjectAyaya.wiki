### This plugin has games?

Yes, it does. It has an universal application (gaming focused) engine dedicated to creating games. It was build to be modular so that any game can be implemented.

### Currently implemented games
| Game name     | Required screen size | FPS    |Stability       |
|:---------------:|:---:               | :----: |:-----------:   |
| falling_blocks |640 x 640 (5 x 5)   |60FPS   | Very stable ✅  |
| snake          |640 x 640 (5 x 5)   |6 FPS   | Very stable ✅  |

### How to setup gaming

When creating a screen pass an optional arguments like so:
```
video screen create [name] [facing] [x1] [y1] [z1] [x2] [y2] [z2] [GAME_X] [GAME_Y] [GAME_Z]
```
Then use the following commands to play games
```
video game [name] [game_name]
```

### Performance

This game engine was made to be efficient. It uses only 1 CPU thread per game but it will heavily use that one thread. It also was made to save network bandwidth by compressing 2/3 packets. It generates a diff from old frame and a new one and sends only the bits that changed. If no change was done during this new frame no data will be send.

### Input

The game engine supports the following inputs

 - Forward
 - Backward
 - Left
 - Right
 - Up (jump)

Usage of those movements will depend on the game

### Implementing a new game as a developer

First of all you need to fork the repo
![image](https://user-images.githubusercontent.com/50914789/211210872-87ad7c20-cf0b-4bc6-9e4b-a5fda30a29fb.png)

A ⭐ also would be appreciated

![image](https://user-images.githubusercontent.com/50914789/211210894-a4180f37-0459-4320-b22e-4fe365ca19e2.png)

After that you need to add you game name [here](https://github.com/WcaleNieWolny/ProjectAyaya/blob/21b3014979878ae6a6ba30416da3c82bb7ed573b/minecraft/src/main/kotlin/me/wcaleniewolny/ayaya/minecraft/command/VideoCommandCompletion.kt#L42) and add a match statement [here](https://github.com/WcaleNieWolny/ProjectAyaya/blob/0d15f3c0664515d12b659a6398121c6052863224/ayaya_native/main/src/player/game_player.rs#L234)
Then you implement this game in a new rust file. Create a 'your_game.rs' file in the [apps](https://github.com/WcaleNieWolny/ProjectAyaya/tree/master/ayaya_native/main/src/apps) folder, add `pub mod your_game;` into [mod.rs](https://github.com/WcaleNieWolny/ProjectAyaya/blob/master/ayaya_native/main/src/apps/mod.rs), create a new struct like so `pub struct YourGame {}` in `your_game.rs` and do `impl Game for YourGame {}`. You can use [this](https://github.com/WcaleNieWolny/ProjectAyaya/blob/master/ayaya_native/main/src/apps/falling_blocks.rs) as an example. Just remember - YOU are responsible for all the calls to the [VideoCanvas struct](https://github.com/WcaleNieWolny/ProjectAyaya/blob/0d15f3c0664515d12b659a6398121c6052863224/ayaya_native/main/src/player/game_player.rs#L47). There are no sanity validations! After you finish please create a [PR](https://github.com/WcaleNieWolny/ProjectAyaya/pulls) 😃 

  