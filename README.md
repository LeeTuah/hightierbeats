# HighTierBeats

<p align="center">
  <img src="assets/htb_logo.png" alt="HighTierBeats Logo" width="350">
</p>

HighTierBeats is a rhythm game built in OpenGL and C++.

Refer to the following links for more info on the project

- [How to Play the Game](https://www.youtube.com/watch?v=fzMCu_hO5es) (Video Link)
- [How to Use the Level Editor](https://www.youtube.com/watch?v=aj2r1SJC35A) (Video Link)
- [How to Install](markdowns/install_instructions.md)

## Tech Stack

1. Language: C++
2. Graphics API: OpenGL Version 3.3 Core
3. Libraries: GLFW, GLAD, GLM, freetype2, stb_image.h, miniaudio.h and Dear ImGui

## Gameplay Mechanics

- **Moving the shield orthogonally**: `WASD` or Arrow Keys
- **Moving the shield diagonally**: Press two keyboard input at the same time (eg. `W + D` to face the shield top-right)
- **Menu Navigation**: `W, S` or Arrow Keys
- **Select an Item**: `ENTER` or `SPACE`
- **Pause Game/Back**: `ESC`
- **How to Hit**: Whenever a shard is in range of being hit, the game checks whether the shield is aligned against the Shard, and that you are holding the respective keys for that alignment.
- **Score and Accuracy**: The closer you hit the shard to the actual timing, the more points you get (500 for Perfect, 300 for Great, 100 for Good). This also impacts the overall accuracy aswell.
- **Combos**: The more combos you have, the more score you will accumulate aswell.
- **Skill Rating**: Depending on your accuracy, the game hands you a skill rating (S, A, B, C,...) at the end of the beatmap, provided that you beat it. 

## Screenshots of the project

### Main Menu of the Game
![Screenshot 1](assets/screenshot_1.png)

### The Beatmap Selection Menu of the Game
![Screenshot 2](assets/screenshot_2.png)
![Screenshot 3](assets/screenshot_3.png)

### In-Game Screenshots
![Screenshot 5](assets/screenshot_5.png)
![Screenshot 4](assets/screenshot_4.png)
![Screenshot 6](assets/screenshot_6.png)
![Screenshot 7](assets/screenshot_7.png)

### Mapmaker for the Game
![Screenshot 8](assets/screenshot_8.png)
![Screenshot 9](assets/screenshot_9.png)
![Screenshot 10](assets/screenshot_10.png)

> [!IMPORTANT]
> **Two beatmaps (looping into the rooms and racing into the night) are incomplete for now.**