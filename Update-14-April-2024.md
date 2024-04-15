# CSS385 Game

This is a game created in several parts for my CSS385 class.

It can be played [here](https://loukylor.github.io/CSS385-Game/).

## Controls

The controls are simple:
 - **WASD** to move around
 - **Mouse** to look around
 - **Space** to jump
 - **Shift** to sprint
 - **E** to grapple

If the controls aren't working, make sure to click inside the player window
(not the tab itself, but the 3d environment) so that your mouse disappears.

## Mechanics

Since last week, I didn't change the mechanics much. The only thing of note that I changed was adding a time limit to the grappling hook. It's set to 3, meaning you can only stay grappled for 3 seconds before it automatically disconnects.

I did change other things, like the general lighting and environment, and the win obelisk has been replaced with a win orb. All of this is more in line with what I had planned visually, but I still don't know about the platforms.

## Challenges

The biggest challenge was definitely writing a shader to make the orb that I wanted. I also spent a lot of time playing around with different platforms and ways of generating them, but couldn't settle on anything. I know that I want the platforms to be more than just cube primitives that are stretched, but all of the procedural generation scripts are made for terrain, not floating islands. I also messed around with different materials, but because the cube primitive is so simple, a material can only do so much. Overall, this week I spent 5-6 hours on everything. Only 1 hour was spent adding a time limit to the grappling hook.
